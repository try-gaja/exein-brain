---
status: emergent
scope: company
description: "One segment: who they are, their pains, how they buy"
last-reviewed: 2026-11-26
tags: [foundations, audience, icp]
related: []
---

# Segment C: Physical AI machines (devices that run a model and act)

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/about · 05-projects/complete-your-brain/history.md -->

<!-- source: https://www.exein.io/about · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots -->
**Physical AI machines: makers of robots, drones, autonomous vehicles and edge AI computers whose devices run a model and act on the physical world.** "When these systems fail or get compromised, the consequence isn't data loss, it's physical harm", in the CEO's words. Exein has led with this buyer since 2026, and Karamba now writes pages for the same people: cobot makers, drone mission computers, robots on ROS 2.

## Segment at a glance

<!-- source: https://grandnewswire.com/story/exein-debuts-at-computex-partnering-globally-to-advance-new-apac-cybersecurity-standards-32409 · https://www.exein.io/industries/robotics -->
| Item | Value |
|---|---|
| Revenue | / |
| Employees | / |
| Funding | [HYPOTHESIS] Venture-funded robotics and edge AI makers, and the industrial computer makers that build their platforms: a round or a production order sets the date to design security in |
| Team it serves | The embedded and robotics software team and its security architect |
| Typical stack | ROS 2 on embedded Linux, NVIDIA Jetson or Intel Core Ultra, containers on the device, a stock Ubuntu or a Yocto image |

## Pain points

<!-- source: https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a · https://www.exein.io/industries/robotics · https://static.onlogic.com/resources/downloads/OnLogic_2026_Solution-Brief_Exein_Kernel-Level-Cybersecurity_LA4-EN.pdf · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| A machine that acts | "Physical AI makes decisions in milliseconds", and a compromised one moves | "51% Over half of industrial employees believe that the robotic systems in their organization are at significant risk of being hacked", on Exein's robotics page | [HYPOTHESIS] One incident with a moving machine ends the customer's trust in the whole product |
| No cloud in the loop | "Devices can't always be patched, can't always reach the cloud, and can only use the compute in the box itself" | A defence that depends on the network fails when the robot is offline | Detection in a cloud console arrives after the machine acted |
| The model on board | "Protection of proprietary AI/ML model weights and inference pipelines at the edge", OnLogic's brief with Exein | [HYPOTHESIS] The model is the company's main asset, copied with the device | The device leaves the maker's control the day it ships |
| Hardening a root user can undo | SELinux, AppArmor and IMA are "operating-system controls that an attacker with root privilege can disable or bypass", in a competitor's words | A stock Ubuntu image shipped as it is | [HYPOTHESIS] The team built for motion, and security waits for the first customer audit |

## Goals

| Goal | How they measure it |
|---|---|
| Ship a machine customers trust | [HYPOTHESIS] Deployments past the customer's security review, incidents in the field |
| Meet the rules that are coming | IEC 62443, the EU AI Act and, for medical robots, the FDA, the rules Exein's robotics page names |
| Keep the model theirs | [HYPOTHESIS] Model extraction and tampering attempts blocked on the device |

## Value proposition

**The machine blocks any action outside its policy at the kernel, before it executes, offline and in milliseconds, and the model on board stays yours.** It leads here because only in this segment a compromised device moves.

## Current alternatives

<!-- source: 02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md · 02-wiki/01-product-marketing/01-context/04-competitive/karamba-security.md -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | The machine relies on network isolation at the customer's site | The defence runs on the machine, offline too |
| Do it yourself | SELinux, AppArmor or Falco on the robot's computer, ROS 2 security settings | Enforcement at the kernel that a root user cannot switch off, and the incident traced across the fleet |
| Allocate budget | Karamba XGuard, which writes pages for robot and drone makers, or Sternum | One platform from the build to the field, with Analyzer on the same firmware |

## Barriers

<!-- source: https://www.linkedin.com/posts/gary-walshe-3077084_embeddedworld-cra-cybersecurity-activity-7437518951154298880-QDz2 · https://karambasecurity.com/content/as-chief-architect-at-a-cobot-manufacturer-shipping-stock-ubuntu-with-ros-2 -->
- **The real-time budget.** Every millisecond and every CPU point goes to motion and inference; Exein's CCO states 1% CPU overhead.
- **A stock operating system.** Robots ship on stock Ubuntu with ROS 2, where no build pipeline adds a security layer.
- **Security after the demo.** [HYPOTHESIS] A team racing to its first production batch puts security after the product works.

## Buying process

<!-- source: https://grandnewswire.com/story/exein-debuts-at-computex-partnering-globally-to-advance-new-apac-cybersecurity-standards-32409 · https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a -->
| Item | Value |
|---|---|
| Who signs | [HYPOTHESIS] The CTO, who also chooses the compute platform |
| Budget | [HYPOTHESIS] A per-machine licence in the bill of materials, decided with the platform |
| Sales cycle | [HYPOTHESIS] Decided at design time, with the compute platform, then shipped with every machine |
| Way in | The edge AI platform the maker already chose, AAEON, OnLogic, ASRock Industrial or Premio boards on NVIDIA Jetson or Intel, with Exein validated on them |
| Owner after the signature | The robotics software team and its security architect |

## Channels

<!-- source: https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a · https://techcrunch.com/2026/09/15/new-italian-unicorn-exein-rides-the-physical-ai-wave/ -->
- **The edge AI platform makers.** AAEON, OnLogic, ASRock Industrial and Premio show Exein Runtime on their edge AI computers.
- **The edge AI events.** EDGE AI Taipei of the EDGE AI FOUNDATION and COMPUTEX, where Exein demonstrates on robots and industrial PCs.
- **The Physical AI story in the press.** TechCrunch named Exein a unicorn on the Physical AI wave on 2026-09-15.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
