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
repositories is stored once. It deliberately does **not** drop an article that
matches itself — that bug (#113) previously blocked re-crawls from repairing
missing PDFs.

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
keeps affiliation evidence in `article.extra` instead. See
[[Spider Reference]] for how to trace a stored row back to its origin.
