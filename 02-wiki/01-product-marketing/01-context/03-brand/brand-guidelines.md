---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-11-26
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.9 | source: https://cdn.prod.website-files.com/685fce904fe880c8d21eee20/css/exein.webflow.686baf75259c3dbc3b7bd94a.f9cdaae41.opt.min.css · 05-projects/complete-your-brain/history.md -->

**Exein is orange #FF7323 on near-black #181818, with white and a scale of greys, set in Aeonik for headings, Inter for text and IBM Plex Mono for labels, under a line mark of two stacked rhombi around a circle.** It sounds like an engineer explaining an attack: a fact or a number first, then the mechanism, then where Exein stops it.

## Logo

<!-- source: https://www.exein.io/blog/new-exein-website-live · https://www.exein.io/ -->
Two stacked rhombi around a circle, "sophisticated linear graphics forming protective layers around the center", followed by the lowercase wordmark "exein", served as an inline SVG in the site's header; the published raster is the favicon, https://cdn.prod.website-files.com/685fce904fe880c8d21eee20/6a637c435a67cc353c80dbdc_exein_favicon.png.

## Colours

| Name | Hex | Used for |
|---|---|---|
| Orange | #FF7323 | The brand colour: buttons, links, the accent and the gradients of the compliance cards |
| Grey 900 | #181818 | Dark backgrounds, and text and button labels on light |
| Black | #000000 | The page background of the dark site |
| White | #FFFFFF | Text and the logo on dark, the secondary buttons |
| Grey 200 | #E7E7E7 | Body text on dark |
| Grey 100 | #F1F1F1 | Light backgrounds |
| Grey 500 | #929295 | Muted text and secondary labels |

## Typefaces

Aeonik, light 300 and regular 400, for headings; Inter, light 300, regular 400 and medium 500, for text; IBM Plex Mono 400 for labels and code.

## Do and do not

| Do | Do not |
|---|---|
| Orange as the one accent, on near-black or on white | A second saturated colour on exein.io: the blues of the Photon site and the CRA microsite are those sites' own |
| Aeonik light for large headings, Inter for every paragraph | The Replica and Jet Brains Mono of the identity before 2025 |
| The mark in white on dark and in near-black on light | The Neon Lime of the 2018 identity |
| IBM Plex Mono for labels, versions and code | Bracketed working labels left in live copy, as on the Photon site |

## Voice principles

<!-- source: https://www.linkedin.com/company/exein · https://www.exein.io/blog/java4shell-containing-cve-2026-114938-while-you-patch-the-jvm · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices -->
[HYPOTHESIS] The company states no voice principle; these are our reading of its LinkedIn page, its blog and its product pages.

1. **The fact first.** A post or an article opens on a number or an event: "Almost half of the vulnerabilities found in WordPress last year shipped with no patch at all on the day they were disclosed."
2. **Then the mechanism.** The attack is explained step by step, with its CVE and its citations, before Exein appears in it.
3. **Engineer to engineer.** The kernel, eBPF, the firmware image and the build are named as they are; fear is never the argument.
4. **The limit said out loud.** "Detection only for now: on-device blocking is planned for a later release."

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
