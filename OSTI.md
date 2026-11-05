# OSTI

DOE-funded research from OSTI.GOV. `src/open_ire/spiders/osti.py`.

- API docs: <https://www.osti.gov/api/v1/docs>
- Endpoint: `https://www.osti.gov/api/v1/records`
- Transport: **JSON API**

```
pixi run scrapy crawl osti
pixi run scrapy crawl osti -a terms="university of washington"
pixi run resume osti --skip-existing-with-files   # re-attempt missing PDFs
```

The `search-terms` task works too, but its `page` argument is required even
though OSTI ignores it: `pixi run search-terms osti "university of washington" ""`.

## What we query

The spider searches two **fielded** parameters, never the general `q`. With no
`-a terms=`, the phrases are `OPEN_IRE_INSTITUTION_NAMES` (12 entries), not
`OPEN_IRE_SEARCH_TERMS`.

| Request | Parameter | Value |
| --- | --- | --- |
| 1 | `research_org` | every name in one query, each quoted, joined with ` OR ` |
| 2…n | `author` | one query per name, after collapsing names with identical words |

Every request also carries `has_fulltext=true`, `rows=100`, and `page`,
incrementing. Pagination continues while a full page comes back — counted on
**records returned**, not records kept, so filtering cannot truncate a crawl
early.

The 12 configured names produce **11 requests**: one `research_org` query plus
**10** `author` queries. `_distinct_by_words()` drops a name whose words are
already covered, comparing on `\w+` tokens so punctuation is ignored —
`univ. of washington` (same words as `univ of washington`) and
`washington u., seattle` (same words as `u. washington, seattle`) are the two
dropped with the current list.

### Why these two fields

OSTI stores each author's affiliation inside the author entry itself:

```
Nde, Jules [University of Washington] (ORCID:0000000215715637)
```

So `author` reaches author affiliations and `research_org` reaches the
organization credited with the work, while neither reaches the indexed PDF full
text that `q` searches. Verified 2026-11-04 against record
[10158090](https://www.osti.gov/biblio/10158090), whose only mention of UW is in
its PDF:

| Probe on `osti_id=10158090` | Hits |
| --- | --- |
| no field filter (control — the record exists) | 1 |
| `q="university of washington"` | **1** |
| `author="university of washington"` | **0** |
| `research_org="university of washington"` | **0** |

### How the two fields behave

Measured 2026-11-04 with `rows=1`, reading `X-Total-Count`:

| Query | Hits | Conclusion |
| --- | --- | --- |
| `research_org="university of washington"` | 1,536 | |
| `research_org="harborview"` | 5 | |
| `research_org="university of washington" OR "harborview"` | 1,539 | `OR` unions correctly |
| `research_org="washington of university"` | 428 | word order matters |
| `author="university of washington"` | 41,135 | |
| `author=university of washington` (unquoted) | 41,135 | quotes ignored |
| `author=washington of university` (reversed) | 41,135 | word order ignored |
| `author="university of washington" OR "friday harbor lab"` | 19 | `OR` is matched as a literal word |

That is why `research_org` takes one combined query and `author` needs one per
name. It is also why `author` returns other institutions sharing those words,
such as Washington State — which the per-record check removes.

### `contributing_org` is not queryable

`contributing_org` is listed as a
[record-list parameter](https://www.osti.gov/api/v1/docs#endpoints-recordlist),
but the API ignores it. Measured 2026-11-04, against an unfiltered corpus
total of **5,176,672**:

| Probe | Hits |
| --- | --- |
| no filter at all (the corpus total) | 5,176,672 |
| `contributing_org="university of washington"` | 5,176,672 |
| `contributing_org="zzzz nonexistent org xyzzy"` | 5,176,672 |
| `research_org="zzzz nonexistent org xyzzy"` (control) | 0 |

A value matching nothing still returns the whole corpus, while the same nonsense
value on a working fielded parameter returns none of it. The field is still
*read* from each returned record (see below); it is only the query parameter
that does not work.

## How affiliation is determined

Every returned record is checked against its own affiliation metadata in
`parse()` before an item is yielded, so a rejected record costs no PDF download
and no SharePoint upload. OSTI's search returns complete records, not just
identifiers, so no second request is needed.

**Fields read** — `OstiSpider.WORK_AFFILIATION_FIELDS`, plus author brackets:

| Field | Kind |
| --- | --- |
| `research_orgs` | work |
| `sponsor_orgs` | work |
| `contributing_org` | work |
| `assignee` | work — patents |
| `authors` `[...]` | author |

Either kind alone is enough to keep the record.

**Not read:** `title`, `description`, `subjects`. A report *about* a UW facility
is not UW's work — [2311080](https://www.osti.gov/biblio/2311080), *"Evaluation
of the Radioactive Material Release in the Harborview Research Building"*, was
authored at Brookhaven and names UW only in its title and abstract. A test pins
this.

**Matching.** `_is_our_institution()` takes one institution string, strips the
`of washington, st. louis` label (see below), normalizes whitespace and case,
and returns true if any entry of `OPEN_IRE_INSTITUTION_NAMES` appears in it as
a substring. Fields packing several institutions with semicolons are split
first, so one collaborator's city cannot disqualify another's match.

There is no exclusion list. `OPEN_IRE_EXCLUDED_INSTITUTIONS` was removed once
the ambiguous names carried their city.

### How OSTI writes UW's name

OSTI catalogues institutions in an abbreviated, inverted style — `Univ. of
Alaska, Fairbanks`, `Oak Ridge National Lab.` — and UW is no exception. Several
other universities share the words: Washington University in St. Louis,
Washington State, George Washington, and Eastern, Central and Western
Washington.

The forms beginning with "Washington" are therefore ambiguous on their own, so
`OPEN_IRE_INSTITUTION_NAMES` pairs each with its city; no other
Washington-named university is in Seattle. The unambiguous forms carry no city
and match anywhere, including `University of Washington, Tacoma`.

Matched and rejected examples, all pinned by tests in
`tests/spiders/test_osti.py`:

| Matched | Rejected |
| --- | --- |
| `University of Washington, Seattle, WA (United States)` | `Washington Univ., St. Louis, MO (United States)` |
| `Univ. of Washington, Seattle, WA (United States)` | `Washington University, St. Louis, MO (United States)` |
| `Washington Univ., Seattle (USA). Dept. of Physics` | `Washington U., St. Louis` |
| `Washington U., Seattle, Astron. Dept.` | `Washington State University, Pullman, WA (United States)` |
| `U. Washington, Seattle (main)` | `George Washington Univ., Washington, DC (United States)` |
| `University of Washington, Tacoma, WA (United States)` | `Western Washington University` |
| `Friday Harbor Laboratories` | `Easthern Washington University, …` (OSTI's own misspelling) |
| `Harborview Injury Prevention and Research Center` | `Pacific Northwest National Laboratory (PNNL), Richland, WA` |

**The St. Louis label.** OSTI labels some Washington University in St. Louis
records `Univ. of Washington, St. Louis, MO`, which contains our name verbatim.
`_ST_LOUIS_LABEL_RE` removes `of washington,? st\.? louis` from the string
before matching, so those records are rejected.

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

A record with no `title` or no `osti_id` is skipped. `type` is **not set** by
this spider — null for all 278 rows of the 2026-11-04 crawl below.

`extra` keeps `journal_name`, `journal_volume`, `journal_issue`, `publisher`,
`product_type`, `subjects`, `sponsor_orgs`, `research_orgs`,
`contributing_org`, plus three tracing fields:

```python
extra["search_field"] = "author"            # or "research_org"
extra["search_term"]  = "university of washington"
extra["affiliation_evidence"] = {
    "work":   ["Univ. of Washington, Seattle, WA (United States)"],
    "author": ["University of Washington, Seattle, WA"],
}
```

`affiliation_evidence` records what justified keeping the record. Author names
are stored without their affiliations and the `author_affiliation` table is not
populated, so this is currently the only place the affiliation survives a crawl.

For a `research_org` request, `search_term` holds the whole `OR` string rather
than a single name, because that is the query that ran.

Both kinds of evidence are common. In one interrupted bounded crawl on
2026-11-04 — 11 queries, 278 stored records, heavily de-duplicated across the
overlapping `author` queries and **not a random sample** — **108 were kept on
an author affiliation alone**, 17 on a work affiliation alone, and 153 on both;
none were kept without either. Re-measure before relying on the proportions.

## Crawl behavior

`custom_settings`: `DOWNLOAD_DELAY = 1`, `CONCURRENT_REQUESTS_PER_DOMAIN = 4`,
`ROBOTSTXT_OBEY = False` (OSTI's robots.txt restricts Googlebot only;
`/servlets/purl/` is open to other agents), and `BackoffRetryMiddleware` at
priority 560, above the built-in `RetryMiddleware` at 550 — OSTI rate-limits
bursts of PDF downloads with 503s and dropped connections, which retry
successfully after a pause.

Fulltext PDFs can be very large; the 2026-11-04 crawl logged several over
100 MB, tripping Scrapy's `DOWNLOAD_WARNSIZE`, and fetched 1.4 GB in about ten
minutes. Some `links[rel=fulltext]` point at dead external hosts (e.g.
`efw.bpa.gov`); those fail fast on DNS and the article is stored without a file.

`CLOSESPIDER_ITEMCOUNT` caps a run only loosely: `parse()` yields up to 100
items per response, so a run stops well past a small cap.

## Notes

Standard pipeline; see [[Pipeline]]. Recovery runs that re-attempt missing PDFs
use `pixi run resume osti --skip-existing-with-files`, a per-run setting rather
than anything the spider configures.

Record counts on this page were measured on the dates given. OSTI's totals
drift, so re-measure rather than reuse them.
