# CDC Stacks

CDC's institutional repository. `src/open_ire/spiders/cdc_stacks.py`, a thin
subclass of the shared `GSearchSpider`.

- Site: <https://stacks.cdc.gov/>
- API docs: none used
- Transport: **HTML scrape via Playwright**

```
pixi run search-terms cdc_stacks "university of washington"
```

## What we query

```
https://stacks.cdc.gov/gsearch?terms=<term>&maxResults=100
```

Identical in shape to [[NOAA]] — same base class, same parameters, same
unscoped `terms`. Detail pages are at `/view/cdc/<id>`.

Playwright, `USER_AGENT = None`, `DOWNLOAD_DELAY = 10`. A direct `curl` of a
detail page returns **403**.

## Full text and phrases

**Unverified**, for the same reason as NOAA.

## How affiliation is determined

**It isn't**, and no affiliation metadata is captured. Stored `extra` for CDC
Stacks rows contains only:

```
keywords, language, volume, publisher
```

See [[NOAA]] for the full explanation — the two spiders share
`GSearchSpider`, so the gap and its remedy are identical.

For scale: of 10,279 CDC Stacks rows in the 2026-06-16 database, only **120**
contain any UW string anywhere in their stored metadata.

## What we extract

Exactly the same Highwire `citation_*` meta tags as [[NOAA]] — see that page
for the full table — minus NOAA's `citation_text` override. `reference` is the
trailing path segment of `/view/cdc/<id>`.

`extra` does **not** record the search term.

## Notes

Standard pipeline; see [[Pipeline]].
