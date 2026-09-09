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

For other possible query terms, see [Clarivate's advanced query help page](https://webofscience.zendesk.com/hc/en-us/articles/20130361503249-Advanced-Search-Query-Builder).

## How affiliation is determined

**At query time**, via `OG=` — Web of Science's *organization-enhanced* field.
Clarivate curates it, unifying an institution's many name variants under one
canonical heading, so it is closer to OpenAlex's institution ID than to a raw
string match.

`OPEN_IRE_WOS_ORGANIZATION = "University of Washington"` in
`src/open_ire/settings/base.py`.

## What we extract

Title, authors, DOI, publication date (month and season formats both handled),
and the WoS UID as `reference`. `url` is built from the DOI, or the
UID when there is none.

`extra` holds `journal_name`, `wos.type`, and `searched_author`, the author whose search produced this article.

## Notes

Standard pipeline; see [[Pipeline]].
