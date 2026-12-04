---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-26
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · 05-projects/complete-your-brain/history.md -->

**How well a device maker fits Exein, from 0 to 100, read from its site, its product pages, its job ads and LinkedIn.** [HYPOTHESIS] The weights are our reading of the ICP, the customers named and the CEO's account of the market on 2026-11-26, and are re-derived after the first 30 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Device type | [HYPOTHESIS] Industrial IoT, energy, rail, HVAC, medical, automotive electronics, robotics or video surveillance devices, the segments' devices, **15** | [HYPOTHESIS] Consumer electronics or telecom equipment, **8** | [HYPOTHESIS] Devices with no network interface, **0** |
| 2 | Size | [HYPOTHESIS] A maker with several product lines in mass production, or a robotics maker with machines shipped to customers, **20** | [HYPOTHESIS] One product line in production, **10** | [HYPOTHESIS] No device in production, **0** |
| 3 | Their customers | [HYPOTHESIS] Utilities, rail, hospitals, plants, governments, whose rules pass on to the maker, **10** | [HYPOTHESIS] Businesses with no sector rule, **5** | [HYPOTHESIS] Households only, through retail, **0** |
| 4 | The role that opens the door | [HYPOTHESIS] A product security, PSIRT or cybersecurity compliance role, hired in the last twelve months, **10** | [HYPOTHESIS] The role present, **5** | [HYPOTHESIS] Absent, **0** |
| 5 | The technographic tell | [HYPOTHESIS] The Exein component already in its stack: MediaTek Genio, Yocto 5.0 or later, or boards from Kontron, AAEON, SECO, OnLogic or ASRock Industrial, **25** | [HYPOTHESIS] Embedded Linux, Yocto or Buildroot named in its job ads, **12** | [HYPOTHESIS] Neither, **0** |
| 6 | Momentum | [HYPOTHESIS] A new product line, an edge AI product or a CRA statement in the last six months, **10** | [HYPOTHESIS] In the last twelve, **5** | [HYPOTHESIS] None seen, **0** |
| 7 | Hiring into the function | [HYPOTHESIS] Embedded security, product security or CRA compliance roles open, **10** | [HYPOTHESIS] One firmware role open, **5** | [HYPOTHESIS] None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Device type | The product pages of the maker's site |
| Size | The product catalogue and the LinkedIn headcount |
| Their customers | The maker's case studies and industry pages |
| The role that opens the door | LinkedIn people search on the company |
| The technographic tell | The maker's product datasheets and job ads naming the chip, the board or the build system |
| Momentum | The maker's newsroom and LinkedIn page |
| Hiring into the function | The maker's careers page and LinkedIn jobs |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 5

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
