# OSTI

DOE-funded research from OSTI.GOV. `src/open_ire/spiders/osti.py`.

- API docs: <https://www.osti.gov/api/v1/docs>
- Endpoint: `https://www.osti.gov/api/v1/records`
- Transport: **JSON API**

```
pixi run search-terms osti "university of washington"
pixi run resume osti --skip-existing-with-files   # re-attempt missing PDFs
```

## What we query

One request per search term, paginated 100 rows at a time:

| Parameter | Value |
| --- | --- |
| `q` | `"<term>"` — the term, quoted |
| `has_fulltext` | `true` |
| `rows` | `100` |
| `page` | incrementing |

Terms come from `OPEN_IRE_SEARCH_TERMS` (see [[Spider Reference]]).
Pagination continues while a full page comes back — counted on **records
returned**, not records kept, so filtering cannot truncate a crawl early.

## Why not just ask the API for UW articles?

The most common question about this spider, and a fair one — OSTI's API does
support structured querying, and using it would be simpler and cheaper.

**We do use it where it works.** `research_org:` is a real, scoped field
(counts measured 2026-09-07, with `has_fulltext=true`):

```
research_org:"university of washington"                            →    545
research_org:(("university of washington" OR "univ. of washington"
               OR "washington univ") AND seattle)                  →  1,900
```

The second form is broader because OSTI spells the same institution several
ways; `AND seattle` is what keeps Washington University in St. Louis out.

**The gap is authors.** OSTI records an affiliation against each author, inside
the author string, and returns it in the API response:

```
"Shayit, Agam [University of Washington, Seattle, WA (United States)]"
```

But **there is no author field in the query language at all** — not for
affiliations, and not even for names. Every variant silently matches nothing,
including an author who is certainly on the record (verified on 3642246, which
lists Jules Nde):

| Query | Hits |
| --- | --- |
| `osti_id:3642246` | 1 |
| `osti_id:3642246 AND "Nde, Jules"` (plain `q`) | **1** |
| `osti_id:3642246 AND author:"Nde, Jules"` | 0 |
| `osti_id:3642246 AND author:Nde` | 0 |
| `osti_id:3642246 AND authors:"Nde, Jules"` | 0 |
| `osti_id:3642246 AND author_name:"Nde"` | 0 |
| `osti_id:3642246 AND creator:"Nde, Jules"` | 0 |

The name is findable through the general `q` but through no fielded query. An
unrecognised prefix is not rejected — it returns zero results, which looks
identical to "no matches" and is easy to mistake for a real answer.

**Returned is not the same as indexed.** The affiliation is in the JSON we get
back, which is why our own check can read it. It is simply not in anything
OSTI will let us search on.

### Why not query `research_org: OR author_affiliation:`?

This is the natural next question, and the logic is right — that OR is exactly
what we want. It cannot be written as a query because the right-hand side has
no field to name: there is no `author_affiliation:`, and no `author:` either.

So we run precisely that OR, but **client-side**, on the records the broad
query returns. `_affiliation_evidence()` computes the work side and the author
side separately and keeps the record if **either** is non-empty — the same
predicate, evaluated where the data actually is.

**The cost of not doing this is large.** Sampling 1,100 records spread evenly
across the whole result set (2026-09-07), of the 294 that carry a UW
affiliation:

| Where UW was named | Articles | Share of kept |
| --- | --- | --- |
| Only on an author | **146** | **50%** |
| On both work and author | 117 | 40% |
| Only on the work | 31 | 11% |

A `research_org:`-only query reaches at most the bottom two rows — and in fact
fewer, since "work" also covers `sponsor_orgs`, `contributing_org` and
`assignee`, which that query does not search. It would silently drop about
**half** of our real results, with no error to notice.

The author-only share moves with the sample — 50% here, 55% and 65% in two
earlier runs — but it is consistently the **largest** category, and work-only
is consistently the smallest at around a tenth. The conclusion is stable even
though the exact figure is not.

**So the design is: broad query for reach, per-record filter for precision.**
We take everything the scoped query would have given us, plus the
author-affiliated half it cannot see, and discard the full-text noise
ourselves. Roughly three-quarters of what the query returns is dropped, before
any download — though see [the depth gradient](#the-drop-rate-depends-entirely-on-how-deep-you-look),
because the dropped share swings from 0% on the first page to ~100% deep in the
tail.

If OSTI ever indexes affiliation under `author:`, this spider should switch to
a scoped query and drop the filter.

## Full text and phrases: the central problem

**`q` is site-wide.** It searches title, abstract, authors, organizations
**and the indexed full text of the PDF**. A hit therefore proves only that the
phrase appears *somewhere*, possibly in a bibliography.

Verified on record [10158090](https://www.osti.gov/biblio/10158090):

| Probe | Hits |
| --- | --- |
| `osti_id:10158090 AND fulltext:"university of washington"` | **1** |
| `… AND title:` / `description:` / `research_org:` | 0 |

(`author:` is omitted deliberately: it returns 0 for every query, so a zero
there would prove nothing. `title:`, `description:`, `fulltext:`,
`research_org:` and `sponsor_org:` were each confirmed working against a record
where the phrase is known to be present.)

The phrase appears nowhere in that record's metadata or on its biblio page.

**Phrases are quoted but stopwords are dropped.** Reversing the phrase should
return nothing; instead `q="washington of university"` returns **8,584** hits
against 24,109 for the correct order (2026-09-07). "of" is not indexed, so
`"university of washington"` effectively matches the phrase *university
washington* — which also lets "Washington University" (St. Louis) through, and
is one reason the per-record check needs an exclusion list.

Contrast [[PMC]], where the reversed phrase returns **0**: a true phrase match.

**Field scoping exists** and is useful for cross-checking — see
[Why not just ask the API](#why-not-just-ask-the-api-for-uw-articles) above for
the counts and for why it cannot replace the broad query.

## How affiliation is determined

Because the query cannot be scoped without losing recall, **each record is
checked after retrieval** and dropped if it has no UW affiliation.

### The check costs nothing extra

The natural worry is that re-checking means fetching each record again. It does
not. **OSTI's search endpoint returns complete records, not just IDs**, so the
same response that carries the full-text noise also carries the structured
fields needed to judge it. No second request, no lookup — we already have the
answer in hand.

### How it runs

In `parse()`, before an item is yielded:

```python
for record in records:
    evidence = self._affiliation_evidence(record)
    if not any(evidence.values()):
        continue                      # dropped here; never becomes an item
    yield self._parse_record(record, search_term, evidence)
```

`_affiliation_evidence()` collects institution strings from two places, splits
each on semicolons, and tests every one against
`_is_our_institution()`:

```
work    research_orgs, sponsor_orgs, contributing_org, assignee
author  the text bracketed into each author string
```

Empty on both sides → dropped. Because this happens in the spider, **ahead of
the whole pipeline**, a rejected record never reaches `LocalFilePipeline` or
`SharePointPipeline`: we pay for the extra metadata, never for the PDF.

**Fields treated as affiliation** (`OstiSpider.WORK_AFFILIATION_FIELDS`, plus
author brackets):

| Field | Kind | Note |
| --- | --- | --- |
| `research_orgs` | work | performing organization |
| `sponsor_orgs` | work | on OSTI these are UW *centers and departments* — "Inst. for Nuclear Theory", "Beckman Cryo-EM Center" — not funders as in ERIC |
| `contributing_org` | work | bare string, semicolon-separated |
| `assignee` | work | patents; a patent assigned to UW is unambiguous |
| `authors` `[...]` | author | affiliation bracketed into each name |

**Deliberately excluded:** `title`, `description`, `subjects`. A report *about*
a UW facility is not UW's work — record 2311080, *"Evaluation of the
Radioactive Material Release in the Harborview Research Building"*, was
authored at **Brookhaven** and names UW only in its title and abstract. A test
pins this.

Also excluded: `rights`, free-text legalese whose only useful case is already
covered by `assignee`.

**Matching.** `OstiSpider._is_our_institution()` checks one institution string
against two settings lists:

- `OPEN_IRE_INSTITUTION_NAMES` — names identifying UW
- `OPEN_IRE_EXCLUDED_INSTITUTIONS` — other institutions sharing those names
  (Washington University in St. Louis, George Washington, Washington State,
  Western/Eastern/Central Washington)

Plain lowercase substrings, not regexes, so they can be edited without reading
the code. Fields packing several institutions with semicolons are split first,
so one collaborator's city cannot disqualify another's match.

### A worked page

One live page of 100 records, kept 94, dropped 6. Two of them:

**Kept — 3642246**, *"Data for EMSL Project 60202"*

```
research_orgs  ['EMSL']                      ← no UW at the work level
authors[0]     Lipton, Mary [Environmental Molecular Sciences Laboratory]
evidence       {"work": [], "author": ["University of Washington"]}
```

It has 28 authors, **7 of them UW-affiliated**, but nothing at the work level.
**This is precisely the record a `research_org:` query would have discarded.**

**Dropped — 2282471**, *"Transactive Campus Energy Systems"*

```
research_orgs  ['Pacific Northwest National Laboratory (PNNL), Richland, WA']
authors[0]     Katipamula, Srinivas [Pacific Northwest National Laboratory ...]
evidence       {"work": [], "author": []}
```

A PNNL paper with PNNL authors. It appeared only because the phrase sits
somewhere in the PDF, and is discarded before anything is downloaded.

(That page sat early in the results, where UW density is highest — see the
depth gradient below. Across an evenly-spread sample the kept rate is ~27%.)

## Results

Sampling 1,100 records spread evenly across the full result set: **294 kept
(26.7%)**, 806 dropped. Zero kept without recorded evidence; zero dropped
records carrying UW in any affiliation-bearing field.

### The drop rate depends entirely on how deep you look

OSTI returns results by relevance, so a single figure is misleading. Measured
per page (2026-09-07):

| Page | Kept |
| --- | --- |
| 1 | **100%** |
| 25 | 59% |
| 50 | 44% |
| 75 | 34% |
| 100 | 29% |
| 125 | 16% |
| 150 | 8% |
| 175 | 2% |
| 200 | 1% |
| 225 | 0% |
| 240 | 1% |

The first page is entirely UW; past page ~175 almost nothing is. **Any quoted
drop rate is a property of the sample, not of the corpus** — an early-pages
sample gives ~50% kept, an evenly-spread one ~27%. Quote the sampling method
alongside any such number, and re-measure rather than reusing these.

This gradient is also why the spider must page through everything: the deep
pages are mostly noise, but they still contain real UW articles (page 240 held
one).

Known limits, measured on the 23,258-row corpus:

- 4 occurrences (2 distinct strings) remain genuinely ambiguous: two
  `"Washington University (US)"` with no city, and two of the historical
  `"Washington Univ., Richland … Joint Center for Graduate Study"`.
- 12 rows (0.1%) carry no organization metadata at all.
- An article whose only UW connection is in the PDF body is dropped by design.

`"Easthern Washington University"` — misspelled in OSTI's own data — was
slipping past the exclusion list and is now handled explicitly.

## What we extract

| Item field | Source |
| --- | --- |
| `title` | `title` |
| `abstract` | `description` |
| `authors` | `authors`, with the bracketed affiliation and `(ORCID:…)` suffix stripped |
| `doi` | `doi`, with the `https://doi.org/` prefix removed |
| `issn` | `journal_issn`, with a leading `ISSN` label removed |
| `publication_date` | `publication_date` |
| `reference` | `osti_id` |
| `file_urls` | `links[rel=fulltext]` |
| `url` | `links[rel=citation]`, else `https://www.osti.gov/biblio/<osti_id>` |

`type` is not set by this spider.

`extra` keeps `journal_name`, `journal_volume`, `journal_issue`, `publisher`,
`product_type`, `subjects`, `sponsor_orgs`, `research_orgs`,
`contributing_org`, plus two tracing fields:

```python
extra["search_term"] = "university of washington"
extra["affiliation_evidence"] = {
    "work":   ["Univ. of Washington, Seattle, WA (United States)"],
    "author": ["University of Washington, Seattle, WA"],
}
```

OSTI is the only spider that records **affiliation evidence**. It is not the
only one that records its query: [[OpenAlex]] and [[Web of Science]] both store
`extra["searched_author"]`, and [[ERIC]] carries its query in `url`.

## Crawl behavior

`custom_settings`: `DOWNLOAD_DELAY = 1`, 4 concurrent requests,
`ROBOTSTXT_OBEY = False` (OSTI's robots.txt restricts Googlebot only;
`/servlets/purl/` is open to other agents), and `BackoffRetryMiddleware` at
priority 560 — OSTI rate-limits bursts of PDF downloads with 503s and dropped
connections, which retry successfully after a pause. 403 and 404 pass straight
through.

Some `links[rel=fulltext]` point at dead external hosts (e.g.
`efw.bpa.gov`); those fail fast on DNS and the article is stored without a file.

## Notes

- Every record checked (800 live) had both `osti_id` and `title`; the guard for
  their absence is defensive and appears unreachable.
- Standard pipeline; see [[Pipeline]]. Recovery runs that re-attempt missing
  PDFs use `pixi run resume osti --skip-existing-with-files`, which is a
  per-run setting rather than anything the spider configures.
