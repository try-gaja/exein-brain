---
status: emergent
scope: company
description: "What each persona perceives from each asset"
last-reviewed: 2026-11-26
tags: [marketing]
related: []
---

# Messaging matrix

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/03-offer/offerings.md -->

[HYPOTHESIS] Built by us from the offerings, the three segments and the buying committee.

**What the head of product security, the embedded software lead and the head of R&D in each of Exein's three segments perceive from Analyzer, Runtime and the Exein layer already in their build, and what Exein says to each.**

## Matrix by asset, segment and persona

| Asset | Value perceived | Segment | Persona | USP |
|---|---|---|---|---|
| Analyzer, reachability and the CRA mapping | "I ship the release knowing which flaws an attacker can reach, and the CRA file is already written." | Shipping under a cyber rule | Champion/[[02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/profile.md\|Head of Product Security]] | Analyzer ranks each flaw by whether it can be reached and maps it to the CRA inside the build, so the release ships on its date with its evidence |
| Analyzer in the build, the Exein layer in Yocto | "Nothing changed in how we build." | Shipping under a cyber rule | Technical gate/[[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md\|Embedded Software Lead]] | Analyzer runs in Yocto or Buildroot with no agent and the Exein layer already ships in Yocto 5.0, so security enters without a change to the pipeline |
| Runtime, audit-ready incident evidence | "If one of our devices is attacked, I report within 24 hours from its own data." | Shipping under a cyber rule | Decision maker/[[02-wiki/01-product-marketing/01-context/02-personas/head-of-rnd/profile.md\|Head of R&D]] | Runtime records and explains each incident on the device, so the CRA's 24-hour report is written from facts and the fine stays away |
| Runtime, kernel enforcement on the device | "Our installed controllers refuse a command they should not run, before we patch." | Long-life fleets | Champion/[[02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/profile.md\|Head of PSIRT]] | Runtime blocks any action outside the device's normal behaviour at the kernel, offline too, so a flaw in the field cannot be used while the patch waits |
| Runtime, fleet-wide threat intelligence | "I see what happens on our devices before our customer calls." | Long-life fleets | End user/Product Security Engineer | Incidents from every device reach the Runtime console or the maker's SIEM, so the fleet is watched by its maker, wherever it is installed |
| The agents for small devices, Linux lite and RTOS | "It fits the controllers already in the field." | Long-life fleets | Technical gate/[[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md\|Embedded Software Lead]] | Agents run back to Linux kernel 2.6.37 and on ESP-IDF, Zephyr and FreeRTOS, so the fleet already shipped can be protected in its next firmware |
| Photon, policy at the kernel | "The robot refuses any action outside its policy, even offline." | Physical AI machines | Champion/[[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md\|Embedded Software Lead]] | Photon enforces policy in the kernel before an action executes, so a compromised process cannot move the machine |
| Runtime validated on the edge AI platform | "It came with the platform we chose." | Physical AI machines | Decision maker/[[02-wiki/01-product-marketing/01-context/02-personas/head-of-rnd/profile.md\|CTO]] | Exein is validated on AAEON, OnLogic and ASRock Industrial edge AI computers on NVIDIA and Intel, so security is decided once, with the platform |
| One runtime from the machine to the server | "The same console covers the robots and the servers that run them." | Physical AI machines | End user/Security Architect | The same runtime runs on the machines, the servers, the containers and the AI agents behind them, so one team watches one fleet |

## Lead USP per segment

| Segment | Leading USP | Secondary angle |
|---|---|---|
| Shipping under a cyber rule | The CRA evidence written by the build | Already in the Yocto layer, nothing to install |
| Long-life fleets | Attacks refused on installed devices, before the patch | The whole fleet seen by its maker |
| Physical AI machines | Policy at the kernel before the machine acts, offline | Validated on the edge AI platform they chose |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situation behind each row
- [[02-wiki/01-product-marketing/01-context/01-messaging/selling-propositions.md]], one card per persona, what each one gets
- [[01-foundations/03-offer/differentiators.md]], why the company beats the alternative on each asset
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in the Persona column
