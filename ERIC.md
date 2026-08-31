# ERIC

Education literature from the Education Resources Information Center.
`src/open_ire/spiders/eric.py`.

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

`q` is unscoped: it searches everything ERIC indexes, with no way to say
*affiliation*. Results are parsed from HTML with CSS selectors
(`.r_t a` for result links, then `.title`, `.abstract`, `.r_a>div>div` on the
detail page), and pagination follows the "Next Page »" link.

A Bruno collection for exploring the API used to live at `src/api/eric/`; it
was removed in #129 once the HTML spider was written.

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
returns is collected. `extra` is empty for ERIC rows — no organization metadata
is captured.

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

**ERIC has an upgrade path that NOAA and CDC Stacks lack:** its API exposes a
queryable `institution` field, so it could move to query-side filtering like
PMC, rather than needing a per-record check. That is a query change, not an
extraction project.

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

## Notes

Standard pipeline, no overrides — see [[Pipeline]].

## 2025-03-28

* [Intro to the API (YouTube)](https://www.youtube.com/watch?v=SCIxFmJWgD4) states multiple times that the metadata is in the public domain
* Returns 20 results by default, can increase to 200 based on the rows parameter
* Default is to get frequently used fields, but if we want more we need to specify ALL (including frequently used)
