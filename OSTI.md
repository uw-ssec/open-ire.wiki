# OSTI

DOE-funded research from OSTI.GOV. `src/open_ire/spiders/osti.py`.

- API docs: <https://www.osti.gov/api/v1/docs>
- Endpoint: `https://www.osti.gov/api/v1/records`
- Transport: **JSON API**

```
pixi run search-terms osti "university of washington"
pixi run resume osti --skip-existing-with-files   # re-attempt missing PDFs
```

## Contributing Organization (2026-10-22)

- `contributing_org` is listed as [API endpoint](https://www.osti.gov/api/v1/docs#endpoints-recordlist), but does not work: query returns full corpus (2.6M records)

## What we query

One request per search term, paginated 100 rows at a time:

| Parameter | Value |
| --- | --- |
| `q` | `"<term>"` — the term, quoted |
| `has_fulltext` | `true` |
| `rows` | `100` |
| `page` | incrementing |

Terms come from `OPEN_IRE_SEARCH_TERMS` (see [[Spider Reference]]). Pagination
continues while a full page comes back — counted on **records returned**, not
records kept, so filtering cannot truncate a crawl early.

## Why a search hit is not evidence of affiliation

The API docs describe `q` as the *"General query field, will search full record
for provided terms"* — and the full record includes the indexed full text of
the PDF. So a hit means the phrase appears somewhere in the document, possibly
only in a bibliography.

The worked example is [10158090](https://www.osti.gov/biblio/10158090), *"Fish
Passage Center; Columbia Basin Fish and Wildlife Authority, 1993 Annual
Report"*. The string "washington" appears nowhere in its metadata or on its
biblio page, yet the search returns it:

| Probe | Hits |
| --- | --- |
| `osti_id=10158090` + `fulltext="university of washington"` | **1** |
| the same with `title=` / `description=` / `research_org=` | 0 |

It matched the PDF text alone. Every record is therefore checked against its
own affiliation metadata before it becomes an item.

## How affiliation is determined

The check runs in `parse()`, before an item is yielded, so a rejected record
costs no PDF download and no SharePoint upload. It reads the record already in
hand — OSTI's search returns complete records, not just identifiers, so no
second request is needed.

**Fields read** (`OstiSpider.WORK_AFFILIATION_FIELDS`, plus author brackets):

| Field | Kind |
| --- | --- |
| `research_orgs` | work |
| `sponsor_orgs` | work |
| `contributing_org` | work |
| `assignee` | work — patents |
| `authors` `[...]` | author |

**Not read:** `title`, `description`, `subjects`. A report *about* a UW
facility is not UW's work — [2311080](https://www.osti.gov/biblio/2311080),
*"Evaluation of the Radioactive Material Release in the Harborview Research
Building"*, was authored at Brookhaven and names UW only in its title and
abstract. A test pins this.

**Matching.** `OstiSpider._is_our_institution()` checks one institution string
against `OPEN_IRE_INSTITUTION_NAMES`, then rejects it if it also matches
`OPEN_IRE_EXCLUDED_INSTITUTIONS`. Fields packing several institutions with
semicolons are split first, so one collaborator's city cannot disqualify
another's match.

### How OSTI writes UW's name

OSTI catalogues institutions in an abbreviated, inverted style — `Univ. of
Alaska, Fairbanks`, `Oak Ridge National Lab.` — and UW is no exception. The
forms that appear in its affiliation fields:

| Form | Records |
| --- | --- |
| `Univ. of Washington, Seattle, WA` | most common |
| `University of Washington, Seattle, WA` | common |
| `Washington Univ., Seattle, WA` | 449 |
| `Washington U., Seattle` | ~140 |

`Washington Univ., Seattle` is genuinely UW — it covers the Institute for
Nuclear Theory, the Physics department's FEFF papers, and Applied Mathematics
work. It is an abbreviation, **not a former name**: UW was the Territorial
University of Washington from 1861 and the University of Washington from 1891.
The spelled-out "Washington University" is the St. Louis institution, which has
held that name since 1857.

That matters because the short forms are ambiguous and several other
universities share the words:

- Washington University in St. Louis
- Washington State University
- Eastern, Central and Western Washington University
- George Washington University

In OSTI's data the short forms mean UW **only when the string also says
Seattle**; of the matches carrying no city, none are UW.

## Known issues

- **`Washington U., Seattle` is not matched.** `OPEN_IRE_INSTITUTION_NAMES`
  carries `washington univ` but not `washington u.`, so those records — around
  140 occurrences, including a run of UW Astronomy papers — are currently
  dropped. Real UW work is being lost.
- **`OPEN_IRE_EXCLUDED_INSTITUTIONS` exists to undo `OPEN_IRE_INSTITUTION_NAMES`.**
  The `washington univ` entry is broad enough to admit the four universities
  above, and the exclusion list removes them again. Requiring "seattle"
  alongside the ambiguous names would remove most of the need for it.
- **Records naming UW only in `contributing_org`** are rare but real, e.g.
  [1415347](https://www.osti.gov/biblio/1415347).
- **Ambiguous strings.** A bare `Washington University (US)` with no city
  cannot be resolved either way.

## Planned change: narrow the query

The API exposes fielded parameters as well as `q` — `author`, `research_org`,
`sponsor_org` among them — and `author` reaches the affiliation, because OSTI
stores it inside the author's own string:

```
Nde, Jules [University of Washington] (ORCID:0000000215715637)
```

Querying `author="university of washington"` matches that record, and does
**not** match 10158090, whose only mention is in the PDF. So moving from `q` to
`author` plus `research_org` would keep full-text-only matches out at the
source and cut what we retrieve substantially.

The per-record check stays either way. OSTI does not treat a quoted string as a
phrase — reversing the words returns an identical result set — so a scoped
query still returns Washington State, St. Louis and George Washington, and
something has to remove them.

This is not implemented yet; it follows the current filter work.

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

## Crawl behavior

`custom_settings`: `DOWNLOAD_DELAY = 1`, 4 concurrent requests,
`ROBOTSTXT_OBEY = False` (OSTI's robots.txt restricts Googlebot only;
`/servlets/purl/` is open to other agents), and `BackoffRetryMiddleware` at
priority 560 — OSTI rate-limits bursts of PDF downloads with 503s and dropped
connections, which retry successfully after a pause. 403 and 404 pass straight
through.

Some `links[rel=fulltext]` point at dead external hosts (e.g. `efw.bpa.gov`);
those fail fast on DNS and the article is stored without a file.

## Notes

Standard pipeline; see [[Pipeline]]. Recovery runs that re-attempt missing PDFs
use `pixi run resume osti --skip-existing-with-files`, a per-run setting rather
than anything the spider configures.

Record counts in this page were measured against the live API and the
2026-06-16 database; OSTI's totals drift, so re-measure rather than reuse them.
