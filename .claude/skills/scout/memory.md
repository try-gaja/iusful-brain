---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | home, plans, On Demand, About, network, free trial, 43 blog posts, terms and privacy, llms.txt | curl raw HTML, about 115 reads: Next.js server-rendered, every page in the raw HTML | the founders' LinkedIn profiles HTTP 999; StartupItalia 403; ondemand.iusful.it a client-rendered shell; /sicurezza and /aree-legali redirect stubs |
| 2026-11-30 | company | press, investors' posts, the CEO's podcast transcript | Exa search, 3 calls | none |
| 2026-11-30 | competitors | ilTuoAvvocato, Lumine, Lawhive and the alternatives' home pages | curl raw HTML, about 31 reads; Firecrawl search, 10 calls | lexon.it a JavaScript redirect shell; auxilia.cloud 404 |
| 2026-11-30 | audience | the four customers' own sites, job boards, the competitors' pages | curl raw HTML, about 30 reads; Exa search 7 and fetch 1 | healthcademia.com an empty body; eccentrica.it a redirect shell; LinkedIn jobs 404 |
| 2026-11-30 | audience deep | OCF reports, professional rules, reviews, job ads, advisors' pages, Reddit | Firecrawl search 16 and scrape 1, Exa search 11 and fetch 3 | Reddit scrape unsupported and Exa fetch SOURCE_NOT_AVAILABLE on four threads: excerpts only; the OCF 2025 report PDF not found |
| 2026-11-30 | narrative | Meta Ad Library, LinkedIn Ad Library | Chrome, Playwright held by another chat, about 25 page reads | the Meta payer dialog empty; StartupItalia 403 |
| 2026-11-30 | narrative | the site's claims, OCF and WorldCC primary sources | curl raw HTML, 30 reads; Exa 5 | none |
| 2026-11-30 | voice | stylesheet, tokens, logo, company and founders' posts, blog index | curl raw HTML and CSS, about 70 reads; Exa 6; Firecrawl branding 1 | none; the scraper's branding read disagreed with the CSS files, which won |
| _(none yet)_ | | | | |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
