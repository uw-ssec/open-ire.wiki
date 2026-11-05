# Spider Reference

How every spider finds articles, what it queries, and how it decides that an
article belongs to UW. Written to answer one question quickly: **why is this
article in our database?**

Each spider has its own page with the full detail. This page is the overview
and the tracing procedure.

> **On confidence.** Rows marked **verified** were measured against the live
> source; the measurement is recorded on the spider's page. Rows marked
> _unverified_ are read from our code and have **not** been confirmed against
> the source. Please don't promote an unverified row without measuring it.

## At a glance

| Spider | Transport | Query scoped to affiliation? | Full-text search? | Affiliation filter | Records its query? |
| --- | --- | --- | --- | --- | --- |
| [[OSTI]] | JSON API | **Yes** — `research_org` + `author` (verified) | No — fielded, never `q` (verified) | Per record, on metadata | `search_term`, `search_field` |
| [[PMC]] | JSON API (E-utilities) | **Yes** — `[Affiliation]` (verified) | No (field-scoped) | Query-side | **no** |
| [[OpenAlex]] | JSON API | **Yes** — institution ID | No | Query-side + per-author | `searched_author` |
| [[Web of Science]] | JSON API | **Yes** — `OG=` | No (_unverified_) | Query-side | `searched_author` |
| [[ERIC]] | **HTML scrape** | No — site `q` | Site: _unverified_ | **None** | in `url` |
| [[EPA]] | HTML scrape | No — `searchall` | _unverified_ | **None** | **no** |
| [[NOAA]] | HTML scrape (Playwright) | No — `terms` | _unverified_ | **None** | **no** |
| [[CDC Stacks]] | HTML scrape (Playwright) | No — `terms` | _unverified_ | **None** | **no** |

Three spiders do not discover articles and so have no affiliation logic:
[[Datamart]] supplies UW author names, [[OA Evidence]] enriches articles we
already hold, and [[Unavailable Articles]] re-checks them.

## The three ways we establish affiliation

**1. Query-side, structured.** Ask the source for our institution and trust the
answer. OpenAlex filters on an institution *ID*; WoS uses the
organization-enhanced `OG=` field; PMC uses the `[Affiliation]` field tag.
Strongest approach — the source has already disambiguated.

**2. Query-side, by author.** [[OpenAlex]] and [[Web of Science]] search for
*named UW people* supplied by [[Datamart]]. Affiliation is established upstream,
at the person level, and never inferred from the article.

**3. Per record, after retrieval.** [[OSTI]] only. The query cannot be scoped,
so every returned record is checked against its own affiliation metadata and
dropped if it has none.

Everything else — ERIC, EPA, NOAA, CDC Stacks — currently applies **no
affiliation check at all**. A search hit is collected as-is.

## Why an unscoped query is not evidence

A search engine matching your phrase does not mean the article is yours. It may
have matched a title, an abstract, an acknowledgement, or a bibliography.

The worked example is OSTI record
[10158090](https://www.osti.gov/biblio/10158090) — *"Fish Passage Center;
Columbia Basin Fish and Wildlife Authority, 1993 Annual Report"*, research org
*Columbia Basin Fish and Wildlife Authority*. The string "washington" appears
**nowhere** in its metadata, yet it was collected, because the spider then
searched the general `q` parameter. Probing the record field by field isolates
the match (re-measured 2026-11-04):

| Probe (all with `osti_id=10158090`) | Hits |
| --- | --- |
| `q="university of washington"` | **1** |
| `author="university of washington"` | 0 |
| `research_org="university of washington"` | 0 |

It matched the indexed **full text of the PDF**. [[OSTI]] now queries
`research_org` and `author` instead of `q`, so this record is excluded at the
source — but the lesson stands for every spider still issuing an unscoped
query.

## Search terms

Term-based spiders share one list, `OPEN_IRE_SEARCH_TERMS` in
`src/open_ire/settings/base.py` — with one exception: [[OSTI]] searches
affiliation fields, so it defaults to `OPEN_IRE_INSTITUTION_NAMES` instead.

```
friday harbor laboratories
harborview injury prevention and research center
univ. of washington
university of washington
uw.edu
washington sea grant
washington.edu
```

`OPEN_IRE_DEFAULT_TERMS` joins them with commas. Every spider splits that back
apart and issues **one search per term**, so an article can be found several
times over; `DuplicatesPipeline` collapses the repeats.

Override per run with `-a terms="..."`.

## Tracing an article back

Given a row in the `article` table:

**1. `repository`** names the spider (`osti`, `eric`, `noaa`, …). Open that
spider's page for how it queries and what it extracts.

**2. `reference`** is the source's own identifier — the OSTI ID, ERIC number,
PMCID, WoS UID, OpenAlex ID, NOAA/CDC view ID. `url` is the page it came from.
Together `(repository, reference)` is unique, and is the key a re-crawl updates.

**3. `extra`** holds what the spider preserved. The tracing fields differ by
spider:

| Spider | Query recorded as | Affiliation evidence |
| --- | --- | --- |
| OSTI | `extra["search_term"]` | `extra["affiliation_evidence"]` — `{work, author}` |
| OpenAlex | `extra["searched_author"]` | none stored (matched by institution ID) |
| Web of Science | `extra["searched_author"]` | none stored (matched by `OG=`) |
| ERIC | **accidentally**, in `url` — the search URL carries `q=` | none |
| PMC, EPA, NOAA, CDC Stacks | **not recorded** | none |

**4. `extra["duplicate_sources"]`** — added by `DOIDuplicatesPipeline` when the
same DOI was found in another repository. The article that arrived **first**
survives; each later duplicate is dropped and appended here:

```json
"duplicate_sources": [
  {"repository": "osti", "reference": "1249268",
   "title": "Evidence-based evaluation of the cumulative effects of ...",
   "publication_date": "2016-03-18"}
]
```

So a NOAA row can carry proof that OSTI held the same paper. Fields that
differ from the surviving row (title, publication date, type) are recorded too.
**Check this before concluding a spider never found an article** — it may have
found it and been de-duplicated away.

**5. `created_at` / `updated_at`** bound the crawl that produced the row.

**6. Related tables**, all keyed on `article_id`:

| Table | Holds |
| --- | --- |
| `articlefile` | downloaded files — `url`, `path`, `store_url` (SharePoint), `checksum`, `size`, `extension` |
| `articlefilereference` | files referenced but not downloaded — `source_url` plus `url` |
| `authorship` | article ↔ author links, with `author_order` |
| `authoridentifier` | per-author ORCID / OpenAlex ID / email, by `authority` |
| `articleoaevidence` | open-access evidence — `kind`, `source`, `supports_oa`, raw `data` |

If `extra` records no query, re-run the source's search by hand with each term
below to work out which one matched — and remember that where a source searches
full text, the phrase may not appear in the metadata at all.

## Common questions

**Does OSTI search full text?**
No — not any more. It queries the `research_org` and `author` parameters, and
neither reaches the indexed PDF text that the general `q` searches. `author`
works for this because OSTI stores each author's affiliation inside the
author's own string. See [[OSTI]].

**Then why does OSTI still check each record?**
Because a fielded query is not a precise one. `author` ignores quotes, word
order and punctuation, so it still returns Washington State, Washington
University in St. Louis and George Washington. Every record is checked against
its own affiliation metadata before it becomes an item.

OSTI's search endpoint returns **complete records**, not just IDs, so the
response that carries the noise also carries the affiliation fields needed to
judge it. The check costs no extra request, and it runs before the item is
yielded, so rejected records never reach the download or upload stages. See
[[OSTI]] for the code path and a worked example.

**Then why doesn't PMC need that?**
Because NCBI indexes affiliation and lets us query it — `[Affiliation]`. Same
data, different API capability. See [[PMC]].

**Why not copy OSTI's filter to NOAA and CDC Stacks?**
A filter needs something to check. Those spiders capture no affiliation
metadata at all, so the check would reject everything. They need extraction
work first — and we have not yet confirmed the sources even publish it. See
[[NOAA]].

**Why match institutions by name at all, given the ambiguity?**
Only where we must. [[OpenAlex]] uses an institution ID and needs no name
matching; [[Web of Science]] uses a curated organization field. Name matching
is the fallback for sources that offer nothing better, and it is why [[OSTI]]
has to distinguish UW from Washington University in St. Louis, Washington
State, George Washington and the Eastern/Central/Western Washington
universities — all of which share the words.

**An article I expected is missing — where do I start?**
Check `extra["duplicate_sources"]` on other rows first: it may have been found
and de-duplicated into a copy from another repository. For [[OpenAlex]] and
[[Web of Science]], check whether the author is in [[Datamart]]'s current-faculty
list at all. For [[OSTI]], check whether the record has any affiliation metadata
— if it has none, the filter drops it by design.

**An article is present but looks unrelated to UW — how did it get in?**
Check its `repository`. If it is ERIC, EPA, NOAA or CDC Stacks, no affiliation
check was applied and a search hit was enough. If it is OSTI, check
`extra["affiliation_evidence"]` for what justified keeping it.

## Known gaps

- **Only OSTI filters on affiliation.** ERIC, EPA, NOAA and CDC Stacks collect
  whatever their search returns.
- **Half the spiders record no query provenance.** OSTI, OpenAlex and Web of
  Science do; ERIC does accidentally through its `url`; PMC, EPA, NOAA and CDC
  Stacks record nothing, so the term that found an article is unrecoverable
  from our data.
- **NOAA and CDC Stacks capture no affiliation metadata at all.** Their stored
  `extra` holds only `citation_text`, `keywords`, `publisher`, `volume`,
  `language`. `GSearchSpider` reads Highwire `citation_*` meta tags but not
  `citation_author_institution`, and we have not confirmed whether those sites
  publish it. Any affiliation work there needs extraction first.
- **Author affiliations are not stored per author.** The `authoraffiliation`
  table exists but nothing populates it. OSTI keeps its evidence in
  `article.extra` as a stopgap.
- **Full-text and phrase behaviour is unverified for EPA, NOAA and CDC
  Stacks.** NOAA and CDC refuse plain HTTP requests, so probing them needs the
  Playwright stack.
