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

| Spider | Transport | Query scoped to affiliation? | Full-text search? | Affiliation filter |
| --- | --- | --- | --- | --- |
| [[OSTI]] | JSON API | No — site-wide `q` | **Yes** (verified) | Per record, on metadata |
| [[PMC]] | JSON API (E-utilities) | **Yes** — `[Affiliation]` (verified) | No (field-scoped) | Query-side |
| [[OpenAlex]] | JSON API | **Yes** — institution ID | No | Query-side + per-author |
| [[Web of Science]] | JSON API | **Yes** — `OG=` | No (_unverified_) | Query-side |
| [[ERIC]] | **HTML scrape** | No — site `q` | Site: _unverified_ | **None** |
| [[EPA]] | HTML scrape | No — `searchall` | _unverified_ | **None** |
| [[NOAA]] | HTML scrape (Playwright) | No — `terms` | _unverified_ | **None** |
| [[CDC Stacks]] | HTML scrape (Playwright) | No — `terms` | _unverified_ | **None** |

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
**nowhere** in its metadata, yet it was collected. Field-scoped probes isolate
the match exactly:

| Probe | Hits |
| --- | --- |
| `osti_id:10158090 AND "university of washington"` | 1 |
| `osti_id:10158090 AND fulltext:"university of washington"` | **1** |
| `osti_id:10158090 AND title:…` / `description:…` / `research_org:…` / `author:…` | 0 |

It matched the indexed **full text of the PDF**. See [[OSTI]] for the fix.

## Search terms

All term-based spiders share one list, `OPEN_IRE_SEARCH_TERMS` in
`src/open_ire/settings/base.py`:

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

1. **`repository`** names the spider (`osti`, `eric`, `noaa`, …). Open that
   spider's page for how it queries and what it extracts.
2. **`reference`** is the source's own identifier — the OSTI ID, ERIC number,
   PMCID, NOAA/CDC view ID. `url` is the page it came from.
3. **`extra`** holds whatever the spider preserved. For OSTI this includes
   `search_term` (which term found it) and `affiliation_evidence` (which
   institution strings justified keeping it, split into `work` and `author`).
   **Other spiders do not record either yet** — see the gaps below.
4. **`created_at` / `updated_at`** bound the crawl that produced it.
5. **`articlefile` / `articlefilereference`** link to the stored PDF, and
   `articleoaevidence` to any open-access evidence gathered later by
   [[OA Evidence]].

If `extra` has no `search_term`, re-run the source's search by hand with each
of the terms above to work out which one matched — and note that for
full-text-searching sources the phrase may not appear in the metadata at all.

## Known gaps

- **Only OSTI filters on affiliation.** ERIC, EPA, NOAA and CDC Stacks collect
  whatever their search returns.
- **Only OSTI records its search term.** ERIC does it accidentally: its `url`
  is the search URL with the query embedded.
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
