---
status: emergent
scope: company
description: "The category a buyer files the company under"
last-reviewed: 2026-11-26
tags: [foundations, identity]
related: []
---

# Category

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/ · 05-projects/complete-your-brain/history.md -->

**Exein is filed under embedded and IoT device security, and it is the one in the category whose software runs inside the device and stops an attack before it executes, from Linux systems down to microcontrollers.** The others watch the network around the device, scan the code before it ships, or protect servers in the cloud; Exein runs the scan too, inside the build, and maps its findings to the evidence the Cyber Resilience Act asks for.

## Category at a glance

<!-- source: https://techcrunch.com/2026/09/15/new-italian-unicorn-exein-rides-the-physical-ai-wave/ · https://www.exein.io/careers · https://www.businesswire.com/news/home/20260323810047/en/Exein-Unveils-Next-Generation-Runtime-Security-to-Protect-the-AI-Native-World -->
| Item | Value |
|---|---|
| Category the buyer files the company under | [HYPOTHESIS] Embedded and IoT security, the label of the company's start, which TechCrunch calls "its initial focus on IoT", and the budget a device maker's product security team already holds; read from the press and the eight industry pages |
| Where the company moves the category | Runtime security for Physical AI, its own label: the company sets out to "help define an emerging category at the intersection of cybersecurity and Physical AI", runtime security "for systems that cannot be disconnected", robots, autonomous AI agents and edge infrastructure as well as IoT devices |

## Neighbouring categories to stay out of

<!-- weight: 0.55 | source: https://blog.headline.com/p/securing-physical-ai-our-investment · https://www.exein.io/platform · https://photon.exein.io/ -->
[HYPOTHESIS] The line matters because each neighbour has its own buyer and budget: the plant's network team, the application security team that buys per developer, the cloud team that buys per server, a compliance project with an end date. Our reading of the platform pages and of the investor's note that the others "operate far higher in the stack".

| Category | What the buyer sees | What the buyer misses | What it costs the company |
|---|---|---|---|
| OT and IoT network security | A tool that watches the traffic of the devices on a plant or a site | That Exein runs on the device and refuses a command outside its normal behaviour, whoever sent it | Sold to the operator of the plant in place of the maker of the device, and compared on the number of sites monitored |
| Cloud workload and endpoint protection | One more agent for Linux servers and Kubernetes, beside the one the IT security team already runs | That the same agent runs on constrained devices and blocks at the kernel before execution | Priced per server against a tool the buyer already licenses, and read as a server product by a device maker |
| Code and dependency scanners | A vulnerability scanner for developers | That Analyzer reads the firmware binary as it ships and ranks what can be reached on the device | Bought per seat by application security, at the price of a developer tool |
| CRA compliance services | A consultancy or a certification project to reach the CE marking | That the evidence comes out of the product, at every build and every incident, after the certificate too | A one-off budget that ends with the audit, with a consultant as the alternative |

## The types of company in the category

<!-- weight: 0.55 | source: https://www.eenewseurope.com/en/exein-photon-kernel-level-ai-iot-security/ · https://www.exein.io/platform -->
[HYPOTHESIS] Our reading of the category from the platform pages and the trade press.

| Type | Promise | Where it works |
|---|---|---|
| Firmware and binary analysis tools | Find the vulnerable components of a firmware image before release, and write the SBOM | Product security teams preparing a release and its compliance file |
| Device runtime protection | An agent on the device that detects and blocks attacks in the field | Makers of Linux devices with room for an agent |
| Device platforms of the chip, cloud and network vendors | Identity, updates and monitoring of the fleet, bundled with the vendor's chip, cloud or network | Fleets built on that vendor's stack |

<!-- source: https://www.exein.io/platform/exein-runtime · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices -->
**Exein is of the second type, extended down to RTOS and microcontrollers and up to servers and AI agents, and sells the first type beside it, so one vendor covers the device from the build to the field.**

## What the buyer already knows, and what has to be explained

<!-- source: https://cra.exein.io/ · https://www.exein.io/industries/robotics · https://www.exein.io/platform/exein-analyzer -->
| | Words | What follows |
|---|---|---|
| Already known | "firmware", "CVE", "SBOM", "Yocto", "SIEM": the words of the engineering and product security teams, and the ones the Analyzer page and the integrations are written in | The first call can start from the build and the SBOM the team already produces |
| Explained every time | What the CRA asks of a maker, with a 16-question FAQ on cra.exein.io, and what runtime security on a device means: the industry pages open on "What is robotics cybersecurity?" | The CRA deadline opens the conversation, and the demo shows an attack blocked on a device of the buyer's kind |

## Related documents

- [[01-foundations/01-identity/identity.md]], what the company is
- [[01-foundations/04-narrative/positioning.md]], why the company wins inside the category
- [[01-foundations/03-offer/differentiators.md]], the assets behind what it delivers that others do not
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], what a buyer does instead, named competitors included
