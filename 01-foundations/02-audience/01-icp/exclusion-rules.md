---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-26
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · 05-projects/complete-your-brain/history.md -->

[HYPOTHESIS] Our reading of the site, the customers named, the CEO's interviews and the price, written as supposition.

**An account is out when it does not make the device: an operator, a reseller with no firmware of its own, or a maker whose devices run firmware it cannot change.** The account that passes every row and should still not be worked directly is the very large manufacturer that buys its devices from ODMs: it reaches Exein through the ODM that builds for it, and the first conversation is with that ODM.

## General exclusions

<!-- source: https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices · 02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md -->
| Exclusion | Fails when |
|---|---|
| An operator of devices | The account runs devices others make: a utility, an airport, a pipeline, a plant, a hospital |
| No control of the firmware | The account cannot rebuild the firmware of its device, in house or through its ODM |
| No supported platform | The device runs none of Linux, an RTOS, ESP-IDF or Zephyr, the families Exein's agents cover |
| A competitor | The account sells device runtime protection or firmware analysis: Karamba Security, Finite State, Sternum, ONEKEY, Cybellum, RunSafe Security |
| A partner | The account is a chipmaker, an ODM or a board maker that ships Exein in its BSP or its operating system: worked as a partner, never as a buyer |

## Shipping under a cyber rule exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| No rule on its market | The product ships only where no cybersecurity rule applies to it | "Which markets will your next firmware release ship to?" |
| Compliance bought as a service end to end | A consultancy or a notified body produces the SBOM and the reports with its own tools, and the maker owns none of them | "Who produces your SBOM and your vulnerability reports today?" |
| No release after launch | The product gets no firmware update once it is sold | "How many firmware releases does the product get in a year?" |

## Long-life fleets exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| No software after the type test | The certification of the equipment allows no added software after it is tested | "Can you add software to the device once it is certified?" |
| A line at end of life | The product line receives no more firmware | "Will this product line receive firmware updates in the next two years?" |
| The fleet is the operator's alone | The maker has no service contract and never sees what happens on its devices in the field | "Do you support the devices once they are installed, and how do you hear of an incident?" |

## Physical AI machines exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| A closed robot platform | The machine runs a vendor's platform that forbids added software | "Can you add software to the operating system of the machine?" |
| No device in production | The machine is a prototype with no batch shipped to a customer | "When does the first batch ship to a customer?" |
| No Linux-class computer | The machine runs only microcontrollers below the agents' reach | "Which operating system runs the main computer of the machine?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
