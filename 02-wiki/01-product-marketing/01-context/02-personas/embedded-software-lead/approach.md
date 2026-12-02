---
status: emergent
scope: company
description: "One persona, how you reach them"
last-reviewed: 2026-11-26
tags: [persona]
related: []
---

# Embedded Software Lead · Approach

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md -->

This approach is our reading of the role from public sources, until the role comes up in three of Exein's own calls.

**We approach the embedded software lead through their own hardware: the agent's footprint and CPU measured on one of their boards, and an attack it refuses there.** Who they are is in [[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md]].

## Key insights

- **They protect the release by keeping changes out of the build.** The message asks for no change to it.
- **Every kilobyte on the device is a fight with the hardware.** The message brings the footprint measured on their board, never a datasheet claim.
- **Hardening a root user can switch off is what they ship today.** The message shows the kernel refusing, never criticises their AppArmor.
- **On a robot, the control loop comes first.** The message puts the CPU number before the security argument.

## Pain hypotheses

1. **Security reaches the team as tickets and tools added to the sprint.** So the release date carries work nobody planned.
2. **The device has no room left for a security agent.** So the line ships without one and waits for the next hardware.
3. **The hardening configured on the image can be undone by a root user.** So the customer's security review finds the gap the team already knows.

## Capabilities

| Hypothesis | What we do | What stops happening |
|---|---|---|
| 1 | Analyzer runs in Yocto or Buildroot with no agent, and the Exein layer is already in Yocto 5.0 | Security work in the release's critical path |
| 2 | Agents from ESP-IDF and Zephyr to Linux back to kernel 2.6.37, the footprint cut by about 70% to fit an ASPEED BMC chip | A product line left without protection for lack of memory |
| 3 | Photon enforces policy in the kernel before execution | A customer review that ends on "root can disable it" |

## Destination

They carry a case to the CTO or the head of R&D: security added without a slip in the release or the performance budget.

| Who it is for | What changes |
|---|---|
| Themselves | No change to the build, and a number for the footprint |
| The CTO or head of R&D | A security answer for the customer, with the release date kept |
| Product security | An agent on the device that records what product security needs |

## Angle and framing

| The move | What it says |
|---|---|
| Lead with | The footprint and the CPU measured on one of their boards, with an attack refused, offered as the proof of concept; never a security pitch |
| The reframe | Security on the device can be part of the platform they build on, already in the BSP, never a tool bolted on at the end |
| Why we matter to them | "It fit our device and nothing changed in the build." |
| What to avoid | Fear language · claims without a benchmark · a request to change the pipeline before the release · slides in place of a board |

## Objections and counters

| Objection | Counter |
|---|---|
| "It will not fit our device." | That is the question to settle on their own board: the agents run from microcontrollers up, and the measure is theirs to keep |
| "Not before the release freeze." | Agreed for the agent; Analyzer runs in the build with no change, and the agent can wait for the next firmware |
| "We already run AppArmor." | It is the right baseline; what it cannot do is hold when root is taken, which the kernel enforcement adds |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/embedded-software-lead/profile.md]], who this person is
- [[01-foundations/03-offer/offerings.md]], what we sell this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the first step offered, and the roles each wedge fits
- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], the first message when a signal fires
