---
status: emergent
scope: company
description: "One persona, how you reach them"
last-reviewed: 2026-11-26
tags: [persona]
related: []
---

# Head of Product Security · Approach

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/profile.md -->

This approach is our reading of the role from public sources, until the role comes up in three of Exein's own calls.

**We approach the head of product security through their own firmware: the flaws an attacker can reach in one image of theirs, and what their devices in the field would record if one were used.** Who they are is in [[02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/profile.md]].

## Key insights

- **Most findings on their list cannot be reached on their device.** The message names the few that can, never the count.
- **The CRA's 24-hour report needs facts from the device, and they have none today.** The message offers the record, never the fear of the fine.
- **The Exein layer may already be in their Yocto build.** The message opens on what they hold, never on a new install.
- **They answer for code the chipmaker and the ODM wrote.** The message treats the BSP as the place to start, never as their failure.

## Pain hypotheses

1. **Every release is triaged by hand from a scan of hundreds of findings.** So days of each release go to deciding what not to fix.
2. **The devices in the field send them nothing.** So an attack is learned of from a customer, and the 24-hour report starts with no data.
3. **The CRA file is rebuilt before each audit from tools and tickets.** So the evidence is stale the day after it is written.

## Capabilities

| Hypothesis | What we do | What stops happening |
|---|---|---|
| 1 | Analyzer ranks each finding by whether it can be reached, inside their Yocto or CI build | The hand triage of findings that do not matter |
| 2 | Runtime records and explains every incident on the device, to the console or their SIEM | Learning of an attack from the customer |
| 3 | Analyzer maps each release to the CRA, and Runtime keeps the incident evidence | The file rebuilt before every audit |

## Destination

They carry a case to the head of R&D: the releases ship on their date and the company can report within 24 hours.

| Who it is for | What changes |
|---|---|
| Themselves | A release signed knowing what an attacker can reach |
| The head of R&D | No release held for triage, and the CRA duty met from the product |
| The firmware team | Fewer tickets, and only the ones that matter |

## Angle and framing

| The move | What it says |
|---|---|
| Lead with | The flaws an attacker can reach in one firmware image of theirs, offered as the free scan; never the CRA's fines |
| The reframe | Compliance comes out of the build and the device, so the evidence stays current without a project before each audit |
| Why we matter to them | "We fix what can be reached and report from what the device recorded." |
| What to avoid | Fear of attacks · counts of CVEs · a new tool for the firmware team to install · a comparison with their scanner by name |

## Objections and counters

| Objection | Counter |
|---|---|
| "We already scan every build." | The scan is the right start; what it leaves is which findings can be reached on the device, which is what Analyzer adds in the same build |
| "The firmware team will not take another tool." | They are right to guard the build; Analyzer runs inside it with no agent, and the Exein layer is already in Yocto 5.0 |
| "We have a consultancy for the CRA." | The consultancy writes the file for the audit; the reports after it need data from the device, which Runtime keeps |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/profile.md]], who this person is
- [[01-foundations/03-offer/offerings.md]], what we sell this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the first step offered, and the roles each wedge fits
- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], the first message when a signal fires
