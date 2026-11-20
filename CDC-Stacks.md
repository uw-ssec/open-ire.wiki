CDC's institutional repository. `CDCStacksSpider` (`src/open_ire/spiders/cdc_stacks.py`) is a thin
subclass of the shared `GSearchSpider`.

- Site: <https://stacks.cdc.gov/>
- API docs: none used
- Transport: **HTML scrape via Playwright**

## What we query

```
https://stacks.cdc.gov/gsearch?terms=<term>&maxResults=100
```

Identical in shape to [[NOAA]]. Detail pages are at `/view/cdc/<id>`.

## What we extract

All from Highwire Press `citation_*` meta tags in the page head:

| ArticleItem field | Meta tag |
| --- | --- |
| `title` | `citation_title` |
| `abstract` | `citation_abstract` |
| `authors` | `citation_author` (repeated) |
| `doi` | `citation_doi` |
| `issn` | `citation_issn` (**BUG**)[^1]|
| `publication_date` | `citation_publication_date` |
| `file_urls` | `citation_pdf_url` |
| `url` | the detail page URL |
| `reference` | trailing path segment of `/view/cdc/<id>` |

`extra` gets `volume`, `publisher`, `journal_title`, `conference`, `language`,
`keywords`. When `citation_journal_title` is absent it falls back to the
`bookDetails-row` definition list, trying the labels "Journal Title", "Journal
Article", then "Source".

[^1]: See issue #114 describing the bug affecting NOAA and CDC Stacks spiders and issue #82 for possible solution.
