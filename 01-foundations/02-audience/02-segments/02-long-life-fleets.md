---
status: emergent
scope: company
description: "One segment: who they are, their pains, how they buy"
last-reviewed: 2026-11-26
tags: [foundations, audience, icp]
related: []
---

# Segment B: Long-life fleets (equipment installed in infrastructure for years)

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a · 05-projects/complete-your-brain/history.md -->

<!-- source: https://www.exein.io/blog/reinventing-iot-security-how-exein-runtime-protects-embedded-devices · https://www.exein.io/ -->
**Long-life fleets: makers of equipment that stays installed in energy, rail, HVAC, water and medical sites for years, the controllers, telematics units, sensors and medical systems their customers run every day.** Their devices "can't always be patched, can't always reach the cloud, and can only use the compute in the box itself", and the operators who run them now ask the maker to answer for what happens on them. Daikin protects its fan coils and room controllers with Exein Runtime, and DB Systemtechnik the connected devices inside its trains.

## Segment at a glance

<!-- source: https://blog.headline.com/p/securing-physical-ai-our-investment · https://www.exein.io/industries/manufacturing · https://www.exein.io/industries/energy -->
| Item | Value |
|---|---|
| Revenue | / |
| Employees | / |
| Funding | Large industrial groups and their engineering arms, Daikin, Hitachi Energy, Deutsche Bahn's DB Systemtechnik: no funding round, a product line budget |
| Team it serves | Product security and the engineering of the product line, with the service teams that support the installed fleet |
| Typical stack | Embedded Linux and RTOS controllers with little memory, IEC 62443 processes; at the customer's site, the operator's network monitoring |

## Pain points

<!-- source: https://www.exein.io/about · https://www.exein.io/industries/industrial-iot · https://www.exein.io/industries/manufacturing · https://www.exein.io/blog/reinventing-iot-security-how-exein-runtime-protects-embedded-devices · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| A fleet that cannot be patched | "Devices can't always be patched, can't always reach the cloud" | "60% of IoT security breaches are caused by unpatched firmware", on Exein's industrial IoT page | [HYPOTHESIS] The maker cannot reach its own devices once the operator owns the site |
| An attack that acts | "When these systems fail or get compromised, the consequence isn't data loss, it's physical harm.", the CEO | "$330k Average cost per incident of IoT security failures", "$4.5M Average cost of a smart factory breach", on Exein's industry pages | [HYPOTHESIS] Liability for a stopped plant or a hospital system lands on the maker's name |
| No room on the device | "devices with limited resources but critical functions", the Daikin case | Security software that does not fit the memory left on the controller | [HYPOTHESIS] The hardware was sized years ago for its function alone |
| The operators' rules | [HYPOTHESIS] "Our customers need us to pass their NIS2 and IEC 62443 checks." | Tenders lost to a maker that passes them | The rules bind the operator, who passes them on to the maker in the contract |

## Goals

| Goal | How they measure it |
|---|---|
| Keep the installed fleet running | [HYPOTHESIS] Field incidents per thousand devices, downtime at the customer's site |
| Win the operators' tenders | [HYPOTHESIS] IEC 62443 certification held, security requirements met in the tender |
| Sell security as a feature | [HYPOTHESIS] Service and security revenue per installed device, the "new revenue stream for OEMs" of Exein's platform page |

## Value proposition

**Every device you have installed refuses a command outside its normal behaviour, connected or not, and you see each incident across the fleet before your customer calls.** It leads here because the fleet is already in the field and stays there for years, where a patch arrives late or never.

## Current alternatives

<!-- source: 02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | A patch campaign when a flaw is published; 31% of device vendors update only when an issue arises or rarely | The device blocks the attack before the patch exists and records it |
| Do it yourself | Hardening with SELinux or AppArmor on the controllers, which a root attacker can switch off | Kernel-level enforcement in an agent sized for constrained devices |
| Allocate budget | The operator's network platform, Claroty or Nozomi Networks, watching the traffic around the device; or Karamba XGuard on the device | Protection the maker ships inside its own product, which the operator's network tool does not see |

## Barriers

<!-- source: https://www.ithome.com.tw/news/175206 · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance -->
- **The device has no room.** On ASPEED's BMC chip Exein cut its footprint by about 70% to fit the ROM, and video cameras "run on tightly constrained firmware and limited memory".
- **Certification freezes the software.** [HYPOTHESIS] Equipment tested against a standard changes its firmware rarely, so an added agent waits for the next generation.
- **The fleet is the operator's.** [HYPOTHESIS] The maker sees its devices only through service contracts, and leaves security to the operator's network.

## Buying process

<!-- source: https://www.linkedin.com/posts/gary-walshe-3077084_exein-asrockindustrial-taipei-activity-7498025196495269889-o7Go · https://job-boards.eu.greenhouse.io/exeinspa/jobs/4989641101 -->
| Item | Value |
|---|---|
| Who signs | [HYPOTHESIS] The VP of engineering of the product line, on the product security lead's case |
| Budget | [HYPOTHESIS] The product line's budget, a per-device licence in the bill of materials |
| Sales cycle | The longest: "weeks of intensive testing and technical validation", then the project runs "from post-evaluation through mass production" |
| Way in | [HYPOTHESIS] The product security lead, when an operator's tender or an incident at a customer asks for device-level protection |
| Owner after the signature | The product security team, with Exein's technical account manager through mass production |

## Channels

<!-- source: https://www.exein.io/blog/exein-kontron-partnership-runtime-security · https://www.linkedin.com/posts/gary-walshe-3077084_cybersecurity-iot-embeddedsecurity-activity-7513512546365161472-iC_q · https://www.linkedin.com/posts/exein_exein-upcoming-events-activity-7518213988317483009-U3kW -->
- **The industrial computer makers.** Kontron makes Exein a standard feature of KontronOS for its 3,000 customers in manufacturing, energy, healthcare, automotive and critical infrastructure.
- **The connectivity operators.** Deutsche Telekom IoT embeds Exein across its hardware and silicon ecosystem for global OEMs.
- **The industrial security fairs.** it-sa in Nuremberg and Embedded World, where the operators' rules are discussed.
- **The named customers.** Daikin and DB Systemtechnik quoted on Exein's home page, read by their peers.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
