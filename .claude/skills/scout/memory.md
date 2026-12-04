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
| 2026-11-26 | company | marketing pages, industry pages, blog posts, partners, careers, Photon and Pulsar and CRA microsites | exa fetch (mcp__exa__web_fetch_exa) | none |
| 2026-11-26 | company | navigation and link map, footer LinkedIn slug, login subdomains | playwright (browser run_code, headless) | runtime.exein.io and analyzer.exein.io: exa fetch returned CRAWL_EMPTY_CONTENT, browser showed login screens only |
| 2026-11-26 | company | founders, LinkedIn profiles and posts, funding press, AWS Marketplace prices | exa search (mcp__exa__web_search_exa) | none. Runtime page counters and agents tab not captured by exa fetch |
| 2026-11-26 | competitors | competitor home, product, services, about and comparison pages (Karamba, Finite State, Claroty), CRA page, industry pages | exa fetch (mcp__exa__web_fetch_exa) | none |
| 2026-11-26 | competitors | navigation link maps (Karamba, Finite State), pricing FAQ accordion | playwright (browser run_code, headless) | finitestate.io/pricing: six of seven FAQ answers stayed collapsed after a text click; only the data residency answer was captured |
| 2026-11-26 | competitors | funding, directories and reviews (G2, Gartner Peer Insights, Capterra, TrustRadius), AWS Marketplace prices, job ads, CRA consultancy offers, open-source tool pages, studies | exa search (mcp__exa__web_search_exa) | none. Crunchbase amounts obfuscated |
| 2026-11-26 | audience | exein.io industry pages, partners, careers, home, CRA microsite | exa fetch (mcp__exa__web_fetch_exa) | none failed; the "case studies" label on seven industry pages renders no content in a plain fetch, the energy page has no label. Playwright not tried, the 12 scraper calls went on page reads |
| 2026-11-26 | audience | partner releases, investor posts, CEO and CCO podcasts and transcripts, LinkedIn posts, job ads (Greenhouse, foundit, karier), iThome | exa search (mcp__exa__web_search_exa) | LinkedIn jobs listing returned 12,000 unrelated roles, no Exein sales ad; Hitachi Energy, Nvidia, Arm, AWS, Intel returned only the investor's list, no device |
| 2026-11-26 | narrative | Runtime page counters, Meta Ad Library (80 cards read after scroll, no login wall) | playwright (browser run_code, headless) | none. The counters a plain fetch returned as "0 X Higher" rendered as "1% / 5X Higher" and "65mb / 3X Higher" after a 6 s wait and a scroll |
| 2026-11-26 | narrative | LinkedIn Ad Library (search URL and root) | playwright (browser run_code, headless) | linkedin.com/ad-library: HTTP 403, Cloudflare "Sorry, you have been blocked", 689 characters, on both the search URL and the root |
| 2026-11-26 | narrative | eight industry pages, Daikin case study, free scan and CRA guide campaign pages | exa fetch (mcp__exa__web_fetch_exa) | none. The "case studies" label on seven industry pages stays empty in a plain fetch |
| 2026-11-26 | narrative | reviews (Gartner, PeerSpot, AWS Marketplace, Capterra, SourceForge), award pages, GitHub, partner releases, fridge-hack coverage, campaign and guide PDFs | exa search (mcp__exa__web_search_exa) | none. G2 returned no Exein page. Searching a customer's name next to a vendor's returns the vendor's own pages first |
| 2026-11-26 | voice | compiled stylesheets, home markup, font declarations, sitemap, blog index pages, button labels and headings of inner pages, Photon and CRA stylesheets, press-kit path probes, image downloads | curl (unauthenticated GET with a browser user agent) | none. Webflow returns a soft 404 of 80,149 characters for any unknown path on exein.io; cra.exein.io/brand/ answers 200 with the title "Page not found" |
| 2026-11-26 | voice | branding format on the home page, the cross-check | firecrawl (mcp__claude_ai_Firecrawl__firecrawl_scrape, branding) | none. It returned colours, fonts and the logo as a data URI; its secondary #0082F3 is a Webflow default, not a brand colour |
| 2026-11-26 | voice | home, platform, about, blog, Photon page, new-website article | exa fetch (mcp__exa__web_fetch_exa) | none. The Runtime performance tiles read "0%" and "0 X Higher" in a plain fetch; the blog index returns only the latest 10 items, the full list needed curl on the paginated index |
| 2026-11-26 | voice | LinkedIn company page posts and the posts of the CEO, CTO, CFO and CCO, brand and agency credits, third-party palette listings | exa search (mcp__exa__web_search_exa) | none. 6 of 8 searches used; the company profile result lists 8 recent posts only, so a cadence before 2026-10-21 cannot be read from it |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
