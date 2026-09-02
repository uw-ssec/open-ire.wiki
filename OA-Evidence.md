# OA Evidence

Two spiders that add open-access evidence to articles we already hold. Neither
discovers articles, and neither has affiliation logic — by the time they run,
affiliation has already been decided.

Both set `ITEM_PIPELINES = {}` and write to the database directly. See
[[Pipeline]].

## oa_license

`src/open_ire/spiders/oa_license.py` — license information from Crossref, with
DataCite as a fallback.

- Crossref: <https://api.crossref.org/works>
- DataCite: <https://api.datacite.org/dois>

Selects articles that have a DOI, then:

1. Requests license info from **Crossref**.
2. Falls back to **DataCite** when Crossref has none.
3. Writes an `ArticleOAEvidence` row.
4. Creates an `ArticleOAStatusTransition` when the license indicates open access.

A license counts as open access when its URL matches one of:

```
creativecommons.org/licenses/      creativecommons.org/publicdomain/
opendatacommons.org/licenses/      opensource.org/licenses/
rightsstatements.org/vocab/InC-EDU  (Educational Use)
rightsstatements.org/vocab/NoC      (No Copyright)
```

## oa_doaj

`src/open_ire/spiders/oa_doaj.py` — matches our articles against the Directory
of Open Access Journals by DOI.

- API docs: <https://doaj.org/api/docs>

Queries `doi:<doi>` against `https://doaj.org/api/articles` and stores the
returned `bibjson` as evidence. Skips articles that already have OA evidence.

## Full text, terms and affiliation: not applicable

Neither spider searches. Both look articles up by an exact DOI taken from our
own database, so there are no search terms, no full-text matching and no
affiliation decision — that was settled when the article was collected.

## Shared behavior

Both extend `BaseOAEvidenceSpider` (`src/open_ire/spiders/oa_evidence.py`),
which supplies the database engine, a polite `User-Agent` carrying
`OPEN_IRE_CONTACT_EMAIL` (`uwtextmine@uw.edu`), `DOWNLOAD_DELAY = 1`, and
`ROBOTSTXT_OBEY = False`.

Both are **DOI-driven**: an article with no DOI is invisible to them.
