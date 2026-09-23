# PMC

Open-access articles from PubMed Central. `src/open_ire/spiders/pmc.py`.

- API docs: <https://www.ncbi.nlm.nih.gov/books/NBK25501/> (E-utilities)
- OA Subset: <https://pmc.ncbi.nlm.nih.gov/tools/openftlist/>
- Transport: **JSON API**, then an S3 bucket listing for the PDF

```
pixi run search-terms pmc "university of washington"
```

## What we query

Three chained requests per term:

**1. `esearch`** — find PMCIDs:

```
"<term>"[Affiliation] AND open access[filter]
```

| Parameter | Value |
| --- | --- |
| `db` | `pmc` |
| `term` | the query above |
| `retmax` | 100 |
| `retstart` | paging offset |

**2. `esummary`** — metadata for each batch of UIDs.

**3. S3 listing** — `https://pmc-oa-opendata.s3.amazonaws.com/?list-type=2&prefix=<PMCID>`
to find the actual PDF key.

`NCBI_API_KEY` raises the rate limit from 3 to 10 requests/second; without it
the spider runs at 1 request/second with no concurrency.

## Full text and phrases

**Neither is a problem here — the query is field-scoped.** `[Affiliation]`
restricts matching to the affiliation field, so full-text mentions cannot
produce a hit.

**Phrases are honored exactly.** Verified 2026-08-31:

| Query | Hits |
| --- | --- |
| `"university of washington"[Affiliation] AND open access[filter]` | 44,940 |
| `"washington of university"[Affiliation]` | **0** |
| `university of washington[Affiliation]` (unquoted) | 247,164 |

The reversed phrase returning 0 confirms true phrase matching; the unquoted
form returning 5× more confirms quoting matters.

## How affiliation is determined

**At query time**, by the source. `"<term>"[Affiliation]` asks NCBI for records
whose affiliation field contains the phrase, so no post-filter is needed and
nothing non-affiliated is ever downloaded.

### Why PMC can do what OSTI cannot

This is the contrast worth understanding, because it explains why the two
spiders look so different.

Both sources hold the same information — an affiliation attached to each
author. The difference is whether it is **indexed and queryable**:

| | PMC | OSTI |
| --- | --- | --- |
| Affiliation stored per author | yes | yes |
| Affiliation **searchable** | **yes** — a dedicated `[Affiliation]` field | **partly** — only inside the author entry, via `author=` |
| Result | query-side filter | broad query + per-record filter |

The difference is that PMC models affiliation as its own field, so a query can
ask for it precisely. OSTI stores it inside the author string, so a query can
only reach it as free text — which matches, but imprecisely, since OSTI does
not enforce quoted phrases. PMC therefore needs no post-filter and [[OSTI]]
does.

**Caveat:** matching is still by *name string*, not by an institution
identifier, so it inherits the usual ambiguity — "Washington University" in
St. Louis is a different institution. Unlike OSTI, no exclusion list is applied.
This has not been measured.

## What we extract

From `esummary`:

| Item field | Source |
| --- | --- |
| `title` | `title` |
| `authors` | `authors`, **personal names only** |
| `doi` | `articleids` entry with `idtype == "doi"` |
| `publication_date` | first of `sortdate`, `epubdate`, `pubdate`, `printpubdate` |
| `reference` | PMCID, from `articleids` |
| `url` | `https://pmc.ncbi.nlm.nih.gov/articles/<PMCID>/` |
| `file_urls` | the S3 listing, matching `PMC<id>.<version>/PMC<id>.<version>.pdf` |

**No ISSN and no abstract are captured** — `esummary` is not queried for them.

`extra` holds `journal_name` (`fulljournalname`, falling back to `source`),
`volume`, `issue`, `pages`, `pmid`, and `collective_authors`.

**Organizational authors are separated out.** Entries with
`authtype == "CollectiveName"` are excluded from `authors`, because
`ParsedAuthor` (backed by `HumanName`) mangles consortium names into bogus
person rows. They are preserved in `extra["collective_authors"]` instead.
Modelling them properly is issue #125.

`extra` does **not** record the search term, so the term that found a PMC
article is unrecoverable from our data — see [[Spider Reference]].

## Notes

`ROBOTSTXT_OBEY = False` — E-utilities is the sanctioned programmatic
interface and NCBI's robots.txt targets the HTML site. Standard pipeline
otherwise; see [[Pipeline]].
