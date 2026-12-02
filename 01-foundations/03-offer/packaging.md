---
status: emergent
scope: company
description: "The plans a buyer chooses between, and the smallest sale"
last-reviewed: 2026-11-26
tags: [foundations, offer]
related: []
---

# Packaging

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c · 05-projects/complete-your-brain/history.md -->

**Exein publishes no plans: it sells two 12-month subscriptions after a demo, Exein Analyzer for the build and Exein Runtime for the fleet, both listed on the AWS Marketplace; the smallest sale is Analyzer.** [HYPOTHESIS] The packages below are our reading of the offers and of the two AWS Marketplace listings, since the site shows no plan.

## The packages

<!-- source: https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c · https://aws.amazon.com/marketplace/pp/prodview-5nr3gigtkiuo6 · https://www.exein.io/platform -->
| Package | For whom | What is included | What is not included |
|---|---|---|---|
| Exein Analyzer | The product security and firmware teams of a maker preparing releases and its CRA file | Unlimited firmware scans for 12 months, binary analysis, the SBOM, reachability scoring, the fixes in the build, the CRA evidence mapping and the Ray agent | Protection of the devices once they ship |
| Exein Runtime | A maker with a fleet of Linux, RTOS or microcontroller devices in the field, and a team running Linux hosts, containers or Kubernetes | The runtime agents for the fleet's device families, the console, fleet-wide threat intelligence, incident and compliance reports, the SIEM and SOAR export; one unit per device the agent runs on, in the AWS listing | The firmware analysis before release |
| The Exein Platform | [HYPOTHESIS] A maker that ships devices and runs them in the field under the CRA, read from "all-in-one runtime security platform" on the home page | Analyzer and Runtime together, the build and the field on one platform | / |

## The value ladder

<!-- source: https://pulsar.sh/ · https://www.exein.io/platform · https://www.exein.io/contact · https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c -->
| Step | What the account gets | When it fits |
|---|---|---|
| Pulsar, open source | The runtime security framework Exein publishes on GitHub, for any eBPF-enabled Linux system | [HYPOTHESIS] An engineer trying runtime security on their own systems before any contact |
| The Exein layer in Yocto and MediaTek Genio | The Exein Security Metalayer, compatible by default in every Yocto build from Release 5.0, and native in MediaTek's Genio platform from IoT Yocto 24.1 | A team building its firmware on Yocto or on MediaTek chips |
| A demo | "Book a demo", the one call to action of the site | Every buyer |
| Exein Analyzer | 12 months of unlimited scans; a free scan was offered on the AWS Marketplace until 2026-07-31 | [HYPOTHESIS] The first paid step, before a release or the CRA file |
| Exein Runtime | The agents on the fleet, counted per device | [HYPOTHESIS] Once the devices are in the field, the fleet growing with every product line |

## Minimum viable sale

[HYPOTHESIS] The 12-month Exein Analyzer subscription, the lower of the two prices listed on the AWS Marketplace.

## How revenue expands

<!-- source: https://www.exein.io/platform · https://aws.amazon.com/marketplace/pp/prodview-5nr3gigtkiuo6 -->
[HYPOTHESIS] With the fleet: Runtime is counted per device the agent runs on, so an account grows with every device shipped, then with each device family and server estate added; the maker can resell the protection to its own customers, "a new revenue stream for OEMs", read from the platform page and the AWS listing.

## Related documents

- [[01-foundations/03-offer/offerings.md]], the offers the plans are built from
- [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]], what each plan costs and on what terms
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the plans are sized for
