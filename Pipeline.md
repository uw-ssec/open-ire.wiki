# Pipeline

What happens to an item between the spider yielding it and a row appearing in
the database. Configured as `ITEM_PIPELINES` in
`src/open_ire/settings/base.py`; the number is the execution order.

| # | Pipeline | Role |
| --- | --- | --- |
| 1 | `DuplicatesPipeline` | Drop repeats within one crawl |
| 2 | `SkipExistingPipeline` | Drop items already in the database |
| 5 | `AuthorIdentifierPipeline` | Store author identifiers |
| 10 | `DOINormalizationPipeline` | Normalize the DOI |
| 20 | `DOIDuplicatesPipeline` | Drop cross-repository DOI duplicates |
| 100 | `LocalFilePipeline` | Download files to disk |
| 200 | `FileReferencePipeline` | Record external file metadata |
| 300 | `SharePointPipeline` | Upload files to SharePoint |
| 400 | `SQLModelPipeline` | Write the article row |
| 410 | `AuthorshipPipeline` | Link authors to the article |

An item dropped at any stage never reaches the later ones — so an article
dropped at stage 1 is never downloaded, never uploaded, and never stored.

## The stages

**1. `DuplicatesPipeline`** — drops an item whose `reference` was already seen
*in this crawl*. Because every spider searches once per term, the same article
legitimately arrives several times; this collapses them. In-memory only, so it
resets each run.

**2. `SkipExistingPipeline`** — drops items already in the database. Off by
default; two independent levels:

- `OPEN_IRE_SKIP_EXISTING` — skip every article already stored.
- `OPEN_IRE_SKIP_EXISTING_WITH_FILES` — skip only those that already have a
  stored file, so file-less articles are re-processed and their PDF retried.

Neither is set by any spider. They are enabled **per run**, through the
`resume` task:

```
pixi run resume osti --skip-existing
pixi run resume osti --skip-existing-with-files
```

which passes `-s OPEN_IRE_SKIP_EXISTING=True` (or `…_WITH_FILES=True`) to
Scrapy, alongside `-s JOBDIR=crawls/<spider>` so the crawl can be resumed.

**5. `AuthorIdentifierPipeline`** — stores identifiers (ORCID, OpenAlex ID,
email) for `AuthorItem`s. Runs early so authors exist before articles link to
them. Matching is by surname plus `ParsedAuthor.likely_same`.

**10. `DOINormalizationPipeline`** — strips `https://doi.org/` and percent
decoding so `doi` holds the bare identifier. The full URL stays in `url`.

**20. `DOIDuplicatesPipeline`** — drops an article whose DOI is already held
under a *different* `(repository, reference)`, so the same paper found in two
repositories is stored once. **The article seen first survives.**

Crucially, the duplicate is not discarded silently: before dropping it, the
pipeline appends a record to the survivor's `extra["duplicate_sources"]`.

```json
"duplicate_sources": [
  {"repository": "osti", "reference": "1249268",
   "title": "Evidence-based evaluation of the cumulative effects of ...",
   "publication_date": "2016-03-18"}
]
```

Any field that differs from the surviving row — title, publication date, type —
is included, so the divergence between the two sources is preserved. This is
the only record that a second spider ever found the article, and it matters
when tracing: a NOAA row may carry proof that OSTI held the same paper.

**Why first-come, and why that is worth watching.** The pipeline keeps whichever
copy arrived first and drops the rest; it has no notion of one source being
better than another. So if [[NOAA]] — which applies no affiliation check — holds
a paper that [[OSTI]] also finds and *has* verified as UW, the unverified NOAA
row is the one that survives, and OSTI's verified copy is dropped into
`duplicate_sources`.

The article is still ours and still correct in this case, since OSTI vouched for
it. But it means **the surviving row is not necessarily the best-attested one**,
and a future cleanup that judges rows by their own metadata should consult
`duplicate_sources` rather than assume the stored row is the whole story.

It deliberately does **not** drop an article that matches itself — that bug
(#113) previously blocked re-crawls from repairing missing PDFs.

**100. `LocalFilePipeline`** — extends Scrapy's `FilesPipeline`, downloading
each `file_urls` entry into `FILES_STORE` under a per-repository subdirectory.
Filenames prefer `Content-Disposition`. Failures are logged, not fatal: the
article is still stored, without a file.

**200. `FileReferencePipeline`** — records metadata for files we reference but
do not download (datasets, external landing pages) into `file_references`.

**300. `SharePointPipeline`** — uploads downloaded files to the configured
SharePoint drive. Skipped when SharePoint is not configured.

**400. `SQLModelPipeline`** — writes the `article` row and its `articlefile`
rows, keyed on the `(repository, reference)` uniqueness constraint, so a
re-crawl updates rather than duplicates.

**410. `AuthorshipPipeline`** — links `author` rows to the article through
`authorship`, creating authors that don't exist yet.

## Where affiliation filtering happens

**Not in the pipeline.** No pipeline checks institution. [[OSTI]] filters
inside the spider, in `parse()`, before yielding — so a non-affiliated record
never enters the pipeline at all and costs no download or upload. Every other
spider applies no check.

### Why not a pipeline stage?

A filtering pipeline would be the tidier place for it, and it was written that
way first. Two reasons it moved into the spider:

**Affiliation is source-shaped.** Deciding whether a record is ours means
reading fields that only that source has — OSTI's `contributing_org` and
bracketed author strings mean nothing to NOAA. A shared pipeline stage would
need per-source knowledge anyway, so the logic belongs with the source.

**Cost.** OSTI drops roughly three-quarters of what it retrieves. Filtering in the spider
means those records never reach `LocalFilePipeline` or `SharePointPipeline`, so
we never download or upload the PDFs. A pipeline stage at position 1 would
achieve the same, but only if it ran before the file stages — and it would
still be carrying source-specific logic.

If a second spider ever needs the same shape of check, the shared parts can be
lifted out then. Generalising before there is a second caller was the mistake
the first version made.

## Spider-specific overrides

Spiders can override any of this via `custom_settings`:

- [[OSTI]] adds `BackoffRetryMiddleware` for rate-limited PDF downloads and
  disables `ROBOTSTXT_OBEY`.
- [[OA Evidence]] and [[Unavailable Articles]] set `ITEM_PIPELINES = {}` and
  write to the database directly — they enrich existing rows rather than
  creating articles.
- [[NOAA]] and [[CDC Stacks]] set `USER_AGENT = None` so Playwright's Chromium
  supplies its own.

## What ends up stored

`article` columns: `abstract`, `authors`, `doi`, `eissn`, `isbn`, `issn`,
`publication_date`, `reference`, `repository`, `title`, `type`, `url`, `extra`,
`created_at`, `updated_at`.

`authors` is an encoded string of names. **Affiliations are not stored per
author** — the `authoraffiliation` table exists but nothing populates it. OSTI
keeps affiliation evidence in `article.extra` instead.

Related tables, all keyed on `article_id`:

| Table | Written by | Holds |
| --- | --- | --- |
| `articlefile` | `LocalFilePipeline` → `SQLModelPipeline` | `url`, `path`, `store_url`, `checksum`, `size`, `extension` |
| `articlefilereference` | `FileReferencePipeline` | `source_url`, `url`, `size`, `extension` |
| `authorship` | `AuthorshipPipeline` | article ↔ author, with `author_order` |
| `authoridentifier` | `AuthorIdentifierPipeline` | `authority` (orcid, openalex, email) + `identifier` |
| `articleoaevidence` | [[OA Evidence]] spiders | `kind`, `source`, `supports_oa`, raw `data` |

See [[Spider Reference]] for the full procedure for tracing a stored row back
to its origin.
