# Unavailable Articles

Re-checks articles we already collected and reports the ones whose source page
or file has disappeared. `src/open_ire/spiders/unavailable_articles.py`.

- Transport: HTTP HEAD/GET against previously stored URLs
- Discovers nothing, stores no articles, has no affiliation logic

```
pixi run resume unavailable_articles
```

**Full text, terms and affiliation: not applicable.** It re-requests URLs
already stored in our database; nothing is searched and nothing is judged.

## What it does

Reads article metadata URLs and downloaded-file URLs from the database,
re-requests each, and writes a dated CSV of everything that no longer resolves.
Output defaults to `output/unavailable_articles.csv`, with the run date
appended to the filename; override with `-a output_csv=...` when invoking
Scrapy directly.

Each row records `article_id`, `repository`, `reference`, `kind` (metadata or
file), `url`, `status_code`, `error`, `request_method`, and `checked_at`.

## Notes

`ITEM_PIPELINES = {}` — it bypasses the article pipeline entirely and writes
CSV instead. It also forces the plain HTTP download handler rather than
Playwright, and sets `CONCURRENT_REQUESTS = 8` with `ROBOTSTXT_OBEY = False`.

Useful when auditing link rot — for example, some [[OSTI]] `fulltext` links
point at dead external hosts such as `efw.bpa.gov`, which this spider surfaces
systematically. See [[Pipeline]] for the normal path an article takes.
