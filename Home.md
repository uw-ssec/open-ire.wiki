Welcome to the Open-IRE Wiki!

> A complex system that works has evolved from a simple system that worked. A complex system built from scratch won’t work. — John Gall, 1975

The purpose of this wiki is to provide a central repository for collaborators to record their open questions, current understanding of how things work, hard-learned lessons, undocumented quirks in APIs, and so on. The wiki is a living document and is not meant to be authoritative or complete.

## Guidelines

1. The wiki is written by human collaborators for themselves.
2. Be concise, use plain language, and be kind to the human reader(s) — most likely a future you and your teammates.
3. If you encounter information that you know is wrong or incomplete, or something can be explained better, make the necessary changes.
4. Add a brief summary of what you did in "Edit message" whenever editing pages.

## Archive of Earlier Wiki Pages

The pages below were largely authored by LLMs and are preserved for reference. They include some useful findings and examples, but also a lot of extraneous information or conjectures, making the pages burdensome to use effectively. If you find something worth carrying forward, check it against the source or your own observations, then summarize it in your own words on a current wiki page.

* **[[Spider Reference]]** — how every spider finds articles, what it queries,
  and how it decides an article is ours. Includes **common questions** (why
  OSTI checks every record, why PMC does not need to, why an expected article
  might be missing) and the procedure for tracing a stored article back to the
  search that found it.
* **[[Pipeline]]** — what happens to an item between the spider and the
  database.

### Spiders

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

### Conventions

Pages record **what the code does today**, with measurements dated and marked
as verified or unverified. If you measure something currently marked
unverified, please update the page and say when you measured it — the sources
change underneath us.
