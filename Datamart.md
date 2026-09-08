# Datamart

Current UW faculty, from the UW Libraries data mart.
`src/open_ire/spiders/datamart.py`.

- Internal PostgreSQL database — not a public API
- Transport: **direct SQL** (SQLAlchemy), no HTTP

```
pixi run resume datamart
```

Requires `DATAMART_USER`, `DATAMART_PASS`, `DATAMART_HOST`, and optionally
`DATAMART_PORT` (default 5432). Raises `RuntimeError` if credentials are
missing.

## What we query

```sql
SELECT e.display_first_name, e.display_last_name, e.uw_netid,
       o."ORCID_ID" AS orcid_id
FROM uw_employees e
LEFT OUTER JOIN oris_orcids o
  ON e.uw_netid = o."UWNetID"
WHERE e.current_faculty_ind = 'Y'
```

No search terms are involved. Rows lacking a first name, last name, or NetID
are skipped.

**Full text and phrases: not applicable.** This is a direct SQL query against a
known schema, not a search engine — there is no relevance ranking, no indexing
and no phrase handling to reason about.

## How affiliation is determined

**This spider *is* the affiliation authority.** It does not infer anything —
it reads UW's own employment records. `current_faculty_ind = 'Y'` is the
definition of "is UW faculty" that the rest of the system depends on.

The author names it produces feed [[OpenAlex]] and [[Web of Science]], which
search *by person* rather than by keyword. That is why those two spiders have
no over-collection problem: affiliation was settled upstream, before any
article was looked at.

### Why this matters more than it looks

Everything the author-search spiders find depends on this list. If a person is
not in it, [[OpenAlex]] and [[Web of Science]] will never search for them, and
their work will not be collected by those routes no matter how UW-affiliated it
is.

Note the scope: **current faculty only** (`current_faculty_ind = 'Y'`). Former
faculty, students, postdocs and staff are outside it. So is anyone whose record
lacks a first name, last name, or NetID.

That is a deliberate boundary, not an oversight — but it means "we did not find
it in OpenAlex" can mean "the author was not on the list", not "the article
does not exist". Worth checking first when an expected article is missing.

## What it produces

`AuthorItem`s with a `ParsedAuthor` and identifiers — NetID-derived email and
ORCID where available. `AuthorIdentifierPipeline` stores them. This spider
produces **no articles**.

## Notes

See [[Pipeline]]. The engine is disposed on spider close.
