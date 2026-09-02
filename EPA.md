# EPA

EPA Science Inventory. `src/open_ire/spiders/epa.py`.

- Site: <https://cfpub.epa.gov/si/>
- API docs: none used
- Transport: **HTML scrape** (meta tags plus page body)

```
pixi run search-terms epa "university of washington"
```

## What we query

```
https://cfpub.epa.gov/si/si_public_search_results.cfm?searchall=<term>&count=<n>
```

| Parameter | Value |
| --- | --- |
| `searchall` | the search term |
| `count` | page size |
| `startIndex` | offset, when `-a page=` is given |

The parameter is literally named `searchall` — unscoped by construction. Result
links (`si_public_record_report.cfm`) are followed to detail pages, and
pagination follows the "Next" link.

## Full text and phrases

**Unverified.** Attempts to read a result count from the search page did not
yield a parseable number, so neither full-text reach nor phrase handling has
been confirmed.

## How affiliation is determined

**It isn't.** No affiliation check; whatever `searchall` returns is collected.

EPA is the smallest repository we hold — 70 rows in the 2026-06-16 database —
and the *most* UW-dense: 43 of 70 (61%) contain a UW string. So the absolute
over-collection is small even though the mechanism is unguarded.

## What we extract

Dublin Core meta tags plus page body:

- `DC.title` → title
- `DC.description` → abstract
- `DC.date.created`, or the "Product Published Date:" body text → publication date
- `#recordID` span → reference
- The "Citation:" paragraph, split on the title, → authors
- `si_public_file_download.cfm` links → file URLs

### Datasets

EPA is the only spider that follows links off-site. When the record page
contains a "DATA/SOFTWARE" section, it extracts non-`epa.gov` links and visits
each one. If the destination is on `data.gov`, it collects the "Download"
buttons from the resource list and records them as `file_reference_urls` —
`(source_url, file_url)` pairs that become `articlefilereference` rows rather
than downloaded files. Multiple dataset links are walked one at a time,
carrying the part-built item through `meta`.

`extra` is **empty** for EPA rows, and the search term is **not** recorded —
see [[Spider Reference]].

## Notes

Standard pipeline; see [[Pipeline]].
