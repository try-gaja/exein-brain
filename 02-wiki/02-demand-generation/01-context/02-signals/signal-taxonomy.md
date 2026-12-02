---
status: emergent
scope: company
description: "The signals that say an account can buy now, by pattern"
last-reviewed: 2026-11-26
tags: [gtm, signals]
related: []
---

# Signal taxonomy

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md -->

[HYPOTHESIS] Our reading of the signals to watch, from the ICP, the three segments, the problem page and the job ads of device makers.

**An account has a reason to buy Exein now when a cybersecurity rule reaches its product, an attack reaches devices like its own, it hires the person who answers for device security, or it chooses the platform of its next machine: these are the critical event of the qualification page, each filed under its pattern and the place it is read.**

## Signal patterns

Every signal carries its pattern, because the pattern says which hypothesis the signal supports.

| Pattern | What it is | The hypothesis it carries |
|---|---|---|
| **Change** | something recently changed: a new hire, funding, a market entry, a tool adopted | this change has created a problem they are actively trying to solve |
| **Gap** | something missing or misaligned, readable from the stack or from what is absent | this gap is costing them and they may not have named it yet |
| **Behavior** | the account has acted: engaged with content, visited pages, commented on the problem space | they are actively thinking about this right now |
| **Trajectory** | stage, hiring pattern and stack combine into a predictable inflection point | a known problem arrives at this stage and they are about to hit it |

## Signal combinations

A signal anybody can buy is a commodity: everybody buys the same funding and hiring feeds and writes on the same day, so a hire or a round on its own tells us what every competitor also sees. A signal enters as part of a combination: two or more data points that live in different systems and that no single tool surfaces together. A bought signal paired with one only we hold is the one competitors cannot see.

| Bought signal | Own signal | Why the pair works |
|---|---|---|
| A product security or CRA compliance role posted | The account's firmware already carries the Exein layer, as a chipmaker or ODM partner reports | The person who will own the problem arrives, and the component they need is already in their build |
| An attack on devices of the account's category in the news | A request for the free scan or a download of the CRA guide from the account | The news put the problem on their desk, and they have started looking |
| A new product line on an edge AI computer announced | The board maker partner, AAEON, OnLogic or ASRock Industrial, names the account as its customer | The platform is being chosen now, with a partner who already ships Exein |
| A CVE published against a common embedded component | The account's last free scan showed that component | Exein knows they are exposed before they do |

## Signals on every segment

### Job descriptions

<!-- source: https://job-boards.greenhouse.io/hp/jobs/6251120004 · https://medtronic.wd1.myworkdayjobs.com/en-US/MedtronicCareers/job/Sr-Product-Security-Engineer---Embedded-IoT_R79961-1 -->
| Signal | Pattern | Where it is read |
|---|---|---|
| A Product Security Engineer, PSIRT Lead or Cybersecurity Compliance Engineer role open | Change | The careers page and LinkedIn jobs: the title, and CRA, SBOM or IEC 62443 in the text |
| A firmware role that names Yocto, Buildroot, embedded Linux or Zephyr | Gap | Job ads: the build stack Analyzer runs in and the agents cover |
| SBOM tools named in a job ad, Syft, Grype, Trivy, Dependency-Track | Gap | Job ads: the do-it-yourself setup Analyzer replaces |

### The site and the LinkedIn page

<!-- source: https://www.tenable.com/blog/cybersecurity-snapshot-iot-vendors-fail-at-vulnerability-disclosures-while-cyber-threats-again -->
| Signal | Pattern | Where it is read |
|---|---|---|
| No vulnerability disclosure policy and no security.txt on the site | Gap | The site's footer and /.well-known/security.txt |
| A CRA statement, a product security page or a PSIRT page added | Change | The site's newsroom and support pages |
| A new connected product line launched | Change | The product pages and the LinkedIn page |

### Public posts and news

| Signal | Pattern | Where it is read |
|---|---|---|
| Devices of the account's category attacked, as the freezer controllers in November 2026 | Change | The news, and the security advisories of the category |
| An executive posting on the CRA, device security or a recent attack | Behavior | The LinkedIn posts of the head of R&D, the CTO or the head of product security |

### Company events

<!-- source: https://www.linkedin.com/posts/exein_exein-upcoming-events-activity-7518213988317483009-U3kW -->
| Signal | Pattern | Where it is read |
|---|---|---|
| The account exhibits at Embedded World, electronica, it-sa, COMPUTEX or EDGE AI Taipei | Behavior | The exhibitor lists of the fairs |

### Public repositories and vulnerability databases

| Signal | Pattern | Where it is read |
|---|---|---|
| A CVE published against the account's own product | Change | The NVD and the account's security advisories |
| The account's Yocto layers on GitHub, meta-exein among them or not | Gap | The account's public repositories |

## Shipping under a cyber rule signals

Segment: [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| A first product announced for the EU market, or a radio product under RED 3.3 | Change | The press and the product pages |
| A CRA gap analysis bought from a consultancy or a notified body named | Behavior | The consultancy's case studies, the account's posts |
| A product classed as important or critical under the CRA | Trajectory | The product type against the CRA's annexes, Class I and Class II |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| A CRA compliance role posted + the Exein layer already in its Yocto build | The owner of the deadline arrives to find the tool already in the build, from the hiring feed and the partner |
| A product launch for the EU + a free scan requested | The release is due and they are measuring it, from the press and Exein's own form |

## Long-life fleets signals

Segment: [[01-foundations/02-audience/02-segments/02-long-life-fleets.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| An operator's tender that asks for device-level security or IEC 62443-4-2 | Change | Public tender portals |
| A security advisory or a recall on the account's installed equipment | Change | The account's support and advisory pages |
| The end of a hardware generation announced | Trajectory | Product roadmaps and the press |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| A tender asking device-level security + the account's controllers on a board Exein is validated on | The requirement and the fit meet, from the tender portal and the partner's list |
| An attack on devices of its category + no disclosure policy on its site | The exposure is public and nobody owns it yet |

## Physical AI machines signals

Segment: [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md]]

| Signal | Pattern | Where it is read |
|---|---|---|
| A funding round for a robotics, drone or edge AI maker | Change | Funding feeds and the press |
| NVIDIA Jetson, Intel Core Ultra or an edge AI board named in the product's datasheet | Change | The product datasheets |
| A first fleet deployment at a customer's site announced | Trajectory | The press and the account's LinkedIn page |

### Proprietary combinations

| Combination | Why it works |
|---|---|
| A funding round + an edge AI platform from an Exein partner in the datasheet | The money and the platform choice arrive together, with the partner who ships Exein |
| A first deployment announced + a security architect role open | The customer's security review is coming, and they are staffing for it |

## Related documents

- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], the critical event these signals point to
- [[02-wiki/02-demand-generation/01-context/02-signals/buying-triggers.md]], the same kind of event as buyers told it on calls
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-library.md]], what can be observed about any company before it is tied to a segment
- [[01-foundations/02-audience/01-icp/icp.md]], the segments each section follows
- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], the outreach each signal opens

<!-- CTA -->
---

## Want your own signal set?

The patterns above are read from your site and your market. The signals worth watching are the ones your won accounts showed in public before they bought.

gaja reads your closed-won and closed-lost deals, finds what the winners had in common before the first call, and checks those signals on every account in your CRM. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
