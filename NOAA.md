# NOAA

NOAA Institutional Repository. `src/open_ire/spiders/noaa.py`, a thin subclass
of the shared `GSearchSpider`.

- Site: <https://repository.library.noaa.gov/>
- API docs: none used
- Transport: **HTML scrape via Playwright**

```
pixi run search-terms noaa "university of washington"
```

## What we query

```
https://repository.library.noaa.gov/gsearch?terms=<term>&maxResults=100
```

| Parameter | Value |
| --- | --- |
| `terms` | the search term |
| `maxResults` | 100 |
| `start` | offset, when `-a page=` is given |

`terms` is unscoped — there is no affiliation parameter. Detail pages are at
`/view/noaa/<id>`.

Requests run through **Playwright** (`meta={"playwright": True}`) with
`USER_AGENT = None` so Chromium supplies its own, and `DOWNLOAD_DELAY = 10`.
The site refuses plain HTTP requests: a direct `curl` of a detail page returns
**403**.

## Full text and phrases

**Unverified.** The 403 above blocks probing without the Playwright stack.
Whether `terms` reaches document full text, and whether quoted phrases are
honored, are both open questions.

## How affiliation is determined

**It isn't** — and worse, **no affiliation metadata is captured at all.**

`GSearchSpider` reads Highwire Press `citation_*` meta tags, but not
`citation_author_institution`. Stored `extra` for NOAA rows contains only:

```
citation_text, keywords, publisher, volume
```

There is no organization, institution, or author-affiliation field to filter
on.

### Why the OSTI fix cannot simply be copied here

A reasonable first instinct is "do what [[OSTI]] does — check each record after
retrieval." That will not work, and the reason is worth being explicit about.

OSTI's filter works because the API hands back structured affiliation fields to
check *against*. NOAA hands back none. Copying the filter would give us a check
with no input: every record would fail it, and we would collect nothing.

The order of work here is therefore the reverse of OSTI's:

1. **First**, find out whether NOAA's pages publish affiliation at all — the
   Highwire standard defines `citation_author_institution`, but we have not
   confirmed NOAA emits it. This needs Playwright, since plain requests get 403.
2. **Then**, if it exists, extract it into `extra`.
3. **Only then** is there anything to filter on.

Until step 1 is answered, we do not know whether affiliation filtering is
possible for NOAA at all.

For scale: of 23,550 NOAA rows in the 2026-06-16 database, only **159** contain
any UW string anywhere in their stored metadata.

## What we extract

All from Highwire Press `citation_*` meta tags in the page head:

| Item field | Meta tag |
| --- | --- |
| `title` | `citation_title` |
| `abstract` | `citation_abstract` |
| `authors` | `citation_author` (repeated) |
| `doi` | `citation_doi` |
| `issn` | `citation_issn` |
| `publication_date` | `citation_publication_date` |
| `file_urls` | `citation_pdf_url` |
| `url` | the detail page URL |
| `reference` | trailing path segment of `/view/noaa/<id>` |

`extra` gets `volume`, `publisher`, `journal_title`, `conference`, `language`,
`keywords`. When `citation_journal_title` is absent it falls back to the
`bookDetails-row` definition list, trying the labels "Journal Title", "Journal
Article", then "Source".

NOAA additionally captures `citation_text` from the `Genericpreview` textarea —
a full citation block that often contains author names and journal details not
otherwise parsed.

`extra` does **not** record the search term, so the term that found a NOAA
article is unrecoverable from our data — see [[Spider Reference]].

## Notes

Standard pipeline; see [[Pipeline]]. Shares all extraction logic with
[[CDC Stacks]] — a change to `GSearchSpider` affects both.
