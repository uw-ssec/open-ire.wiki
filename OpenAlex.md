# OpenAlex

Publications for named UW authors, from OpenAlex.
`src/open_ire/spiders/openalex.py`.

- API docs: <https://docs.openalex.org/>
- Transport: **JSON API**
- Base: `https://api.openalex.org`

```
pixi run search-authors openalex "data/authors.csv"
pixi run search-author openalex "Michelle Habell-Pallán"
```

Unlike the term-based spiders, this is an **author search spider**: it takes
UW author names (typically from [[Datamart]]) rather than search terms.

## What we query

**1. Resolve the author** (when no OpenAlex ID is known yet):

```
/authors?search=<Last, First>&filter=affiliations.institution.id:<institution id>
```

**2. Fetch their publications** by author ID.

`OPEN_IRE_OPENALEX_INSTITUTION_ID` is `i201448701` (University of Washington).

## Full text and phrases

Not applicable — we never issue a free-text subject search. The author search
is a name lookup already constrained by institution.

## How affiliation is determined

**The strongest approach we have**, in two layers.

**Layer 1 — query-side, by institution ID.** The author search is filtered on
`affiliations.institution.id`, a stable OpenAlex identifier. This avoids name
ambiguity entirely: no string matching, no "Washington University" confusion,
no exclusion list.

**Layer 2 — per-author disambiguation.** When a name returns several
candidates, `_disambiguate_authors()` applies two filters in sequence:

1. **Name match** — discard candidates whose `display_name` is not plausibly
   the searched author (`ParsedAuthor.likely_same`), which catches composite
   OpenAlex records.
2. **Institutional affiliation** — among name matches, keep only those with
   `years_at_institution(our_institution_id)`.

If the result is still ambiguous, the author is **not guessed at**. They are
written to `OPEN_IRE_OPENALEX_AMBIGUOUS_AUTHORS_FILE`
(`output/openalex_ambiguous_authors.csv`) for manual resolution, with the
reason recorded — "no candidates with matching display name" or "no
name-matched authors with institutional affiliation".

`years_at_institution()` also gives us affiliation *years*, which no other
spider provides.

### Why an ID beats a name

Every other spider matches institutions by **name**, which is why [[OSTI]]
needs an exclusion list for Washington University in St. Louis, George
Washington, Washington State and the rest. Names are ambiguous, abbreviated
inconsistently, and occasionally misspelled in the source.

`i201448701` has none of those problems. It is UW or it is not. No exclusion
list, no substring matching, no misspellings to chase.

This is why OpenAlex is the model to aim at where a source supports it — and
why, where a source does not, we fall back to names reluctantly rather than by
preference.

### Why ambiguous authors are set aside rather than guessed

When two candidates survive both filters, the spider does **not** pick one. It
writes the author to `output/openalex_ambiguous_authors.csv` with the reason
and moves on.

Guessing would silently attach one person's publications to another, which is
worse than a gap: a gap is visible and fixable, a wrong attribution looks like
data. The CSV makes the uncertainty explicit and reviewable.

## A caveat worth knowing

OpenAlex rows contain **no literal UW string** — affiliation was established by
ID, so nothing in the stored metadata says "University of Washington". Of the
10 OpenAlex rows in the 2026-06-16 database, **zero** match a UW string search.

This matters for any retro-cleanup of the existing corpus: **string presence is
a poor proxy for affiliation**, and a cleanup pass that deletes rows lacking a
UW string would wrongly delete every correctly-identified OpenAlex row.

## What we extract

| Item field | Source |
| --- | --- |
| `title`, `authors`, `doi` | the work object |
| `publication_date` | `publication_date` |
| `reference` | the OpenAlex work ID |
| `type` | `type`, normalized to `ArticleType` |
| `url` | `doi`, else `primary_location.landing_page_url`, else the work ID |

`extra` holds `journal_name`, `is_open_access`, `oa_status`, `openalex.type`,
and — importantly for tracing — **`searched_author`**, the UW author whose
search produced this article. Verified present on all OpenAlex rows in the
2026-06-16 database.

Also emits `AuthorItem`s carrying identifiers (OpenAlex ID, ORCID) that
`AuthorIdentifierPipeline` stores.

## Notes

Standard pipeline; see [[Pipeline]]. Emits both `ArticleItem`s and
`AuthorItem`s, counted separately at close.
