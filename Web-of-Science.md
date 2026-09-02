# Web of Science

Publications for named UW authors, from Clarivate Web of Science.
`src/open_ire/spiders/wos.py`.

- API docs: <https://developer.clarivate.com/apis/wos>
- Transport: **JSON API**
- Base: `https://api.clarivate.com/api/wos/`
- Requires `WOS_API_KEY`; the spider raises at startup without it.

```
pixi run search-authors wos "data/authors.csv"
pixi run search-author wos "Michelle Habell-Pallán"
```

An **author search spider**, like [[OpenAlex]] — it takes UW author names, not
search terms.

## What we query

One query per author, combining three constraints:

```
AU=("<Last, First>") AND OG=("University of Washington") AND PY=(2018-<year>)
```

| Clause | Field | Source |
| --- | --- | --- |
| `AU=` | author | the searched name |
| `OG=` | organization-enhanced | `OPEN_IRE_WOS_ORGANIZATION` |
| `PY=` | publication year | `-a start_year` / `-a end_year`, default 2018 to now |

Request parameters: `databaseId=WOS`, `count=25`, `page`, `sortField=PY+D`.

## Full text and phrases

Not applicable — this is a fielded query language, not a free-text search.
Untested empirically (no API key available while writing this page), so the
behavior described here is read from the code.

## How affiliation is determined

**At query time**, via `OG=` — Web of Science's *organization-enhanced* field.
Clarivate curates it, unifying an institution's many name variants under one
canonical heading, so it is closer to OpenAlex's institution ID than to a raw
string match.

Because `AU=` and `OG=` are ANDed, a result must be **both** the named author
**and** UW-affiliated. There is no post-filter and no exclusion list; the
source does the disambiguation.

`OPEN_IRE_WOS_ORGANIZATION = "University of Washington"` in
`src/open_ire/settings/base.py`.

## What we extract

Title, authors, DOI, publication date (month and season formats both handled),
and the WoS UID as `reference`. Document types map through `TYPE_MAP` to
`ArticleType.SCHOLARLY_ARTICLE` or `OTHER`; `url` is built from the DOI, or the
UID when there is none.

`extra` holds `journal_name`, `wos.type`, and — importantly for tracing —
**`searched_author`**, the UW author whose search produced this article.

## Notes

Standard pipeline; see [[Pipeline]].
