---
status: emergent
scope: company
description: "The path a prospect walks, from first sight to the buy"
last-reviewed: 2026-11-26
tags: [gtm, playbook]
related: []
id: prospect-experience-design
---

# Prospect experience

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md -->

[HYPOTHESIS] Our reading of the path, on the channels Exein runs: its LinkedIn posts and the CEO's press and podcasts, the site and its blog, the trade fairs, the free scan and the CRA guide, Pulsar on GitHub, the AWS Marketplace listings and the chipmakers and ODMs that ship Exein.

**The path a device maker walks in its own moves, from the first time someone there sees Exein to the decision to put it in a product line.** The moments are set in advance so that every approach maps onto one, and a prospect skips some, repeats others and comes back.

## Rules of the sequence

- **A direct touch never arrives from nowhere.** It lands only after the indirect ones have built familiarity. The cold email is warm because the experience preceded it.
- **Each touch escalates.** No touchpoint repeats what a prior one said. *Just checking in* is not a touchpoint.
- **The stage gates which touch may fire.** A direct touch at Aware burns the account, and the score of the awareness stages says whether the account is past that.

## TOFU, first contact

### Sees an attack on devices like theirs

| Item | Value |
|---|---|
| What they think | "Would our devices have obeyed that command?" |
| What they do | Reads the news of the freezer attacks of November 2026, then Exein's article on them, shared on LinkedIn |
| What we see | A view of the post and a visit to the blog article, or nothing |
| How we show up | Exein's blog and LinkedIn post on the attack, and the CEO in the press |
| What we give them | The article "What's happening with the fridge hacks across Europe?" |

### Finds the Exein layer already in the build

| Item | Value |
|---|---|
| What they think | "What is this meta-exein layer in our Yocto build?" |
| What they do | A firmware engineer sees the Exein Security Metalayer in a Yocto 5.0 build or in MediaTek's Genio BSP and looks it up |
| What we see | Nothing, unless the chipmaker or ODM partner reports the account |
| How we show up | The chipmaker's and the Yocto Project's documentation of the layer |
| What we give them | The Exein layer and Pulsar, the open-source framework, on GitHub |

### Meets Exein at a fair

| Item | Value |
|---|---|
| What they think | "Is this for devices like ours?" |
| What they do | Visits the Exein booth at Embedded World, electronica, COMPUTEX or EDGE AI Taipei |
| What we see | A badge scan and a name |
| How we show up | Exein engineers demonstrating Runtime live on industrial PCs and edge AI devices |
| What we give them | A live demo, and the offer of the free scan on their own firmware |

### Asks an AI assistant about the CRA

| Item | Value |
|---|---|
| What they think | "What do we have to do for the CRA, and by when?" |
| What they do | Asks an AI assistant or a search engine about the CRA's reporting duty |
| What we see | Nothing, or a visit to cra.exein.io |
| How we show up | cra.exein.io and its 16-question FAQ |
| What we give them | The CRA microsite and the CRA guide |

## MOFU, research and trial

### Takes the CRA guide

| Item | Value |
|---|---|
| What they think | "What does the CRA mean for our product, and what do we report?" |
| What they do | Downloads the CRA guide from the campaign page |
| What we see | A form with a name and a company |
| How we show up | The guide, then a message from Exein within 24 hours |
| What we give them | The CRA 24-hour kit |

### Checks the alternatives

| Item | Value |
|---|---|
| What they think | "How is this different from Karamba, Finite State or our network tools?" |
| What they do | Reads the Analyzer and Runtime pages, Karamba's comparison pages and the AWS listings |
| What we see | Repeat visits to the platform pages, if the site tracks them |
| How we show up | The platform pages, the performance tiles and the partners page |
| What we give them | The differentiators said in the demo: inside the BSP, one runtime from microcontroller to server |

### Sends a firmware image

| Item | Value |
|---|---|
| What they think | "Which of our findings can an attacker actually reach?" |
| What they do | Requests the free scan and shares the image of one device's firmware |
| What we see | A scan request and the firmware image |
| How we show up | An Exein engineer on a session that walks through the results |
| What we give them | Your firmware, scanned: the SBOM, the reachable flaws, the CRA roadmap |

### Sees it run on their board

| Item | Value |
|---|---|
| What they think | "Does it fit our device, and what does it cost in CPU?" |
| What they do | Agrees to the proof of concept on one of their own boards |
| What we see | A POC scheduled, a deal stage in the CRM |
| How we show up | An Exein engineer replaying an attack, agent off then on |
| What we give them | Your board, attacked: what ran, what was refused, the footprint measured |

### Decides to talk

| Item | Value |
|---|---|
| What they think | "Can we bring this to our head of R&D?" |
| What they do | Books a demo from the site's "Book a demo" or replies to the engineer |
| What we see | A booked call |
| How we show up | The account executive with the engineer who ran the scan |
| What we give them | A demo on their own findings, never a generic one |

## BOFU, the decision

### The first call

| Item | Value |
|---|---|
| What they think | "What would this change for our next release?" |
| What they do | The head of product security joins a call with Exein |
| What we see | Deal stage: discovery |
| How we show up | The account executive and a solutions engineer |
| What we give them | The scan results and the use case of their segment |

### The firmware team joins

| Item | Value |
|---|---|
| What they think | "Will it break our build or our device?" |
| What they do | The embedded software lead joins and asks for the footprint and the build steps |
| What we see | Deal stage: technical evaluation |
| How we show up | Exein's solutions engineer and technical account manager |
| What we give them | Analyzer in their Yocto build with no agent, and the footprint measured on their board |

### The champion chooses

| Item | Value |
|---|---|
| What they think | "Is this the one I put my name on?" |
| What they do | The head of product security compares Exein with the alternatives, out of Exein's sight |
| What we see | Afterwards, a request for pricing and terms |
| How we show up | The account executive, answering the questions that come back |
| What we give them | The AWS Marketplace prices and a quote per device |

### The evaluation inside

| Item | Value |
|---|---|
| What they think | "Who pays, and what does it add to the cost per device?" |
| What they do | The head of R&D and procurement weigh the licence against the bill of materials, out of Exein's sight |
| What we see | Afterwards, procurement's questions on terms and volumes |
| How we show up | The account executive, with the partner that already ships Exein |
| What we give them | The cost per device against the CRA's fines and the consultancy it replaces |

### The decision

| Item | Value |
|---|---|
| What they think | "Do we put it in the next firmware of this line?" |
| What they do | The head of R&D signs Analyzer, and Runtime for a product line |
| What we see | Deal stage: closed won or lost |
| How we show up | The account executive and the technical account manager for the rollout |
| What we give them | The rollout plan to mass production, with the technical account manager |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/buyer-journey.md]], how well the prospect knows their own problem at each stage
- [[02-wiki/04-revenue-operations/01-context/02-scoring/awareness-stages.md]], the stage score that gates which touch may fire
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the wedges given at each moment
- [[02-wiki/02-demand-generation/01-context/04-content/funnel.md]], what the content asks at each stage
- [[01-foundations/02-audience/03-archetypes/champion.md]], what the champion fears and needs to say yes
- [[02-wiki/03-sales-enablement/01-context/05-collaterals/sales-deck-outline.md]], the deck sent after the first call

<!-- CTA -->
---

## Want this path drawn from what your buyers did?

The moments above are read from the channels you run. Your CRM, your site analytics and your inbox record which moments the buyers who signed went through, and where the others stopped.

gaja reads those records and rewrites the path from the buyers who signed. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
