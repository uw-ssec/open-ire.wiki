Welcome to the Open-IRE wiki!

## Start here

* **[[Spider Reference]]** — how every spider finds articles, what it queries,
  and how it decides an article is ours. Includes **common questions** (why
  OSTI checks every record, why PMC does not need to, why an expected article
  might be missing) and the procedure for tracing a stored article back to the
  search that found it.
* **[[Pipeline]]** — what happens to an item between the spider and the
  database.

## Spiders

Article discovery:

| Page | Source | Transport | Affiliation check |
| --- | --- | --- | --- |
| [[OSTI]] | OSTI.GOV | JSON API | per record |
| [[PMC]] | PubMed Central | JSON API | query-side |
| [[OpenAlex]] | OpenAlex | JSON API | query-side (institution ID) |
| [[Web of Science]] | Clarivate | JSON API | query-side (`OG=`) |
| [[ERIC]] | eric.ed.gov | HTML scrape | **none** |
| [[EPA]] | EPA Science Inventory | HTML scrape | **none** |
| [[NOAA]] | NOAA repository | HTML scrape (Playwright) | **none** |
| [[CDC Stacks]] | stacks.cdc.gov | HTML scrape (Playwright) | **none** |

Supporting spiders:

* [[Datamart]] — current UW faculty from UW Libraries (feeds OpenAlex and WoS)
* [[OA Evidence]] — `oa_license` and `oa_doaj`, open-access evidence for
  articles we already hold
* [[Unavailable Articles]] — re-checks stored articles for link rot

## Conventions

Pages record **what the code does today**, with measurements dated and marked
as verified or unverified. If you measure something currently marked
unverified, please update the page and say when you measured it — the sources
change underneath us.
