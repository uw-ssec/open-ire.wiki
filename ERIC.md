Education literature from the Education Resources Information Center. `src/open_ire/spiders/eric.py`.

- Site: <https://eric.ed.gov/>
- API docs: <https://eric.ed.gov/?api> — **the spider does not use the API**
- Transport: **HTML scrape of the public website**

```
pixi run search-terms eric "university of washington"
pixi run search-terms eric "university of washington" 2   # a single page
```

## What we query

The spider requests the **website**, not the API:

```
https://eric.ed.gov/?q=<term>&ft=on&pg=<page>
```

| Parameter | Value |
| --- | --- |
| `q` | the search term |
| `ft` | `on` — full-text-available records only |
| `pg` | page number |

`q` is unscoped: it searches everything ERIC indexes, with no way to say *affiliation*. Results are parsed from HTML with CSS selectors
(`.r_t a` for result links, then `.title`, `.abstract`, `.r_a>div>div` on the detail page), and pagination follows the "Next Page »" link.

## Full text and phrases

**Phrases work.** On the API, `"washington of university"` returns **0** while
`"university of washington"` returns 804 — a true phrase match, unlike OSTI.

Whether the website's `q` reaches document full text is **unverified**. What is
clear is that it matches narrative fields: the top hit for
`"university of washington"` is *"The Indian Teacher Education Program at the
University of Washington"* — matched on **title**. Others on page one, such as
*"Teaching STEM through Climate Justice and Civic Engagement"*, show no visible
UW connection at all.

## How affiliation is determined

**It isn't.** The spider applies no affiliation check; whatever the search
returns is collected. 

### The intended approach (not yet implemented)

Per the 2026-08-19 meeting, ERIC affiliation should come from:

| Field | Use? | Why |
| --- | --- | --- |
| `institution` | **Yes** | the authorizing institution |
| `publisher` | **Yes** | often carries the university |
| `sponsor` | **No** | a funding agency — e.g. "Strada Education Foundation" |
| `location` | **No** | geographic, not institutional |

Measured on the API (2026-08-31):

| Query | Hits |
| --- | --- |
| `"university of washington"` (free text) | 804 |
| `institution:"University of Washington"` | 205 |
| `publisher:"University of Washington"` | 490 |
| `institution:… OR publisher:…` | 537 |

So a scoped query returns roughly two-thirds of what the unscoped one does —
the same over-collection shape as OSTI, though by a different mechanism.

### Why ERIC is easier to fix than NOAA or CDC Stacks

ERIC has something [[NOAA]] and [[CDC Stacks]] do not: a **queryable**
`institution` field. That puts it in the same category as [[PMC]] — the fix is
a query change, not an extraction project.

The three cases, in increasing order of difficulty:

| Source | Affiliation is… | Fix required |
| --- | --- | --- |
| [[PMC]] | indexed and queryable | already done |
| **ERIC** | **indexed and queryable**, but we scrape HTML instead of using the API | switch to the API and scope the query |
| [[OSTI]] | present but not queryable | broad query + per-record filter |
| [[NOAA]], [[CDC Stacks]] | not captured, possibly not published | find out whether it exists at all |

The catch for ERIC is that the spider currently scrapes the **website**, which
has no affiliation parameter. Using `institution:` means moving to the API —
a larger change than adding a filter, but a well-understood one.

## What we extract

From the detail page: `title` (`.title`), `abstract` (`.abstract`), `authors`
(`.r_a>div>div`), `eissn`, publication date, ERIC number → `reference`, and the
first `.pdf` link → file URLs.

`extra` is **empty**. Nothing about institution, publisher or sponsor is kept,
so affiliation cannot be re-checked offline from our data.

## Tracing

ERIC records their search term **accidentally**: `url` is the search URL with
`q=` embedded, so the term that found an article is recoverable from the row.
No other non-OSTI spider offers even that.

## Organizational Authors (2026-10-15)

ERIC doesn't distinguish organizational authors from people: "Ohio Department of Education" (EJ480177) appears in the same markup as any personal name, and the API doesn't flag it either. They're rare, but they get parsed as personal names (e.g. "Department of Education, Ohio"), and unlike [[PMC]] there's no signal a fix for #125 could use.

## Initial Implementation Notes (2025-03-28)

* [Intro to the API (YouTube)](https://www.youtube.com/watch?v=SCIxFmJWgD4) states multiple times that the metadata is in the public domain
* Returns 20 results by default, can increase to 200 based on the rows parameter
* Default is to get frequently used fields, but if we want more we need to specify ALL (including frequently used)
