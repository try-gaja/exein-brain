---
status: emergent
scope: company
description: "One persona, who they are"
last-reviewed: 2026-11-26
tags: [persona]
related: []
---

# Embedded Software Lead · Profile

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://karambasecurity.com/content/as-embedded-software-lead-at-a-european-cobot-maker-which-security-vendors -->

This profile is our reading of the role from public sources, until the role comes up in three of Exein's own calls.

**The embedded software lead runs the team that builds the device's firmware and its operating system, and is judged on releases that ship on time and run within the hardware's limits.** This profile says who they are, and the approach page beside it says how we approach them.

## Persona at a glance

<!-- source: https://jobs.neura-robotics.com/offer/cybersecruity-engineer-embedded-rob/489cae6e-cefe-4698-9fcb-f111e7d2702d · https://karambasecurity.com/content/as-chief-architect-at-a-cobot-manufacturer-shipping-stock-ubuntu-with-ros-2 · https://www.exein.io/ -->
| Field | Value |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|Physical AI machines]], where they choose the stack of the robot's computer; [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Shipping under a cyber rule]], where the build they own must produce the evidence |
| Role in the purchase | [[01-foundations/02-audience/03-archetypes/champion.md\|Champion]] in Physical AI machines; the technical gate and the [[01-foundations/02-audience/03-archetypes/end-user.md\|End user]] in the other segments |
| Job titles | Embedded Software Lead · Firmware Engineering Manager · Senior Engineering Manager · Chief Architect · Head of Robotics Software |
| Department | Engineering, R&D |
| Reports to | The head of R&D or the CTO |
| Team size | [HYPOTHESIS] Five to thirty firmware and platform engineers |
| Years in the job | / |
| Came from | Embedded or robotics software engineering |

## A day in their life

- **The build: what broke last night, what blocks the release.**
- Board bring-up and the BSP of the chipmaker or the ODM, Yocto or Buildroot recipes.
- Performance on the device: memory, CPU, boot time, the control loop of a robot.
- Requests from product security that land as tickets on their team.

**Their peaks are the release freeze and the bring-up of a new board.**

**They take risks on schedule, and cover themselves on stability: nothing new enters the build in the last weeks.**

## Responsibilities

**Owns**: the firmware and its build · the operating system image · the BSP integration · the performance budget of the device. **Blamed for**: a late release · a field failure · a device that misses its performance. **They are asked to own security in the build without owning the security decisions.**

## Tools

<!-- source: https://www.exein.io/platform/exein-analyzer · https://grandnewswire.com/story/exein-debuts-at-computex-partnering-globally-to-advance-new-apac-cybersecurity-standards-32409 · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots -->
| Tool | What for, and how they feel about it |
|---|---|
| Yocto, Buildroot | The firmware image, theirs and guarded against changes |
| The chipmaker's BSP, MediaTek Genio, NVIDIA Jetson, Intel | The platform the product is built on, chosen once per generation |
| ROS 2, Ubuntu | The robot's software, often shipped on a stock distribution |
| SELinux, AppArmor | Hardening they configure when asked, and know a root user can undo |

**They decide what enters the build and cannot decide what the product must comply with.**

## Pain points

<!-- source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance · https://resiliencemedia.co/italys-exein-launches-ai-agent-to-tackle-security-risks-in-connected-infrastructure/ -->
| How they say it | What is really happening | Deeper truth |
|---|---|---|
| "it was complex and it creates a lot of friction", the CEO on embedded security | Each security tool asks for a change to the build | [HYPOTHESIS] Security arrives as work on their team with no time added |
| "little room for heavyweight security software" | The device's memory and CPU were sized for its function | Every kilobyte added is a fight with the hardware team |
| "leaving engineers to work out which an attacker could actually exploit" | Their engineers triage findings they did not create | [HYPOTHESIS] They pay for the scanner's noise in hours |

**The mechanism.** [HYPOTHESIS] Security reaches them as tickets, tools and kilobytes they did not plan for, so they protect the release by saying no, the role's way to keep the device shipping.

### What they do about it today

| Situation | What they do | What it costs |
|---|---|---|
| A long list of findings before release | Defer what cannot be explained | Findings that come back after release |
| A request to add security on the device | Configure SELinux or AppArmor on the image | Hardening a root user can switch off |
| A new board or platform | Take the BSP as the chipmaker ships it | Whatever the BSP carries, Exein included where MediaTek or Yocto ship it |

## Jobs to be done

1. **Ship the release on time and within the device's limits.**
2. **Add security without changing how we build.** [HYPOTHESIS] Read from the CEO's "friction" and from Analyzer's "without leaving your build environment".
3. **Fix only the findings that matter on our device.**

## Fears and concerns

- **An agent that breaks the device.** A crash in the field from a security component is theirs.
- **A build that changes in the last weeks.** A new tool at release time risks the date.
- **Performance lost.** A robot that slows its control loop fails its customer test.
- **Noise.** A scanner that floods the team with findings costs them a sprint.

## Objectives

| Item | Value |
|---|---|
| Measured on | Releases on time · field defects · performance on the device |
| Cares about | A clean build and a stable device |
| Measures own success | A release that passes every test the first time |
| Winning looks like | A product that ships and is never recalled |
| Looks bad if | A late release, a crash in the field |
| What they want and do not say | [HYPOTHESIS] Fewer requests from security, not more |

**They are measured on shipping, and security only ever reaches them as a cost to it.**

## Why they matter to us

- **They decide whether the agent fits.** Their validation opens the door to Runtime; the same power stops it on one benchmark.
- **They hold the build Analyzer runs in.** Analyzer needs no agent and runs in Yocto, the one security tool that asks them for nothing.

## Disqualifying questions

| Question | Why it kills the deal |
|---|---|
| "Can your team change the firmware image, or does your ODM own it?" | No access to the image means no agent and no build integration |
| "Which operating system runs the main computer of the device?" | None of Linux, an RTOS, ESP-IDF or Zephyr ends the fit |
| "Is there memory left on the device for a security agent?" | No room on the current generation pushes the deal to the next |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/approach.md]], how we approach this person
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in a purchase and who holds them
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the Segment row names
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], the stories told through this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
