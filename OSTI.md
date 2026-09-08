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

**The gap is author affiliations.** OSTI records an affiliation against each
author, inside the author string:

```
"Shayit, Agam [University of Washington, Seattle, WA (United States)]"
```

but its `author:` index contains **names only**. The affiliation text is not
indexed:

```
author:"university of washington"   →  0 records
```

So there is no structured query that asks for *"articles with a UW author."*
The only query that reaches that text is the broad `q`, because `q` searches
**every field at once** — and the PDF full text comes along with it. We cannot
subscribe to just the author field.

**The cost of not doing this is large.** Measured across 1,000 live records,
of the 346 genuine UW articles:

| Where UW was named | Articles | Share |
| --- | --- | --- |
| Only on an author | **190** | **55%** |
| On both work and author | 122 | 35% |
| Only on the work | 34 | 10% |

A `research_org:`-only query would silently drop the 190 — more than half of
our real results, invisibly, with no error to notice.

**So the design is: broad query for reach, per-record filter for precision.**
We take everything the scoped query would have given us, plus the
author-affiliated half it cannot see, and discard the full-text noise
ourselves. About 65% of what the query returns is dropped, before any download.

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
| `… AND title:` / `description:` / `research_org:` / `author:` | 0 |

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

### A worked page

One live page of 100 records, kept 94, dropped 6. Two of them:

**Kept — 3642246**, *"Data for EMSL Project 60202"*

```
research_orgs  ['EMSL']                      ← no UW at the work level
authors[0]     Lipton, Mary [Environmental Molecular Sciences Laboratory]
evidence       {"work": [], "author": ["University of Washington"]}
```

It survives only because one of its 28 authors is UW-affiliated. **This is
precisely the record a `research_org:` query would have discarded.**

**Dropped — 2282471**, *"Transactive Campus Energy Systems"*

```
research_orgs  ['Pacific Northwest National Laboratory (PNNL), Richland, WA']
authors[0]     Katipamula, Srinivas [Pacific Northwest National Laboratory ...]
evidence       {"work": [], "author": []}
```

A PNNL paper with PNNL authors. It appeared only because the phrase sits
somewhere in the PDF, and is discarded before anything is downloaded.

(That page was unusually dense at 94% kept; the average over 1,000 records is
about 35%.)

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

## Results

On 1,000 live records for `"university of washington"`: **346 kept (34.6%)**,
654 dropped. Zero kept without recorded evidence; zero dropped records carrying
UW in any affiliation-bearing field.

Known limits, measured on the 23,258-row corpus:

- 5 institution strings (0.02%) are ambiguous — two `"Washington University
  (US)"` with no city, two the historical `"Washington Univ., Richland …
  Joint Center for Graduate Study"`.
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

**OSTI is currently the only spider that records either.**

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
