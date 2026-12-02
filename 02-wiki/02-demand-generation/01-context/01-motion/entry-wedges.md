---
status: emergent
scope: company
description: "Deliverables a prospect would feel stupid refusing"
last-reviewed: 2026-11-26
tags: [gtm, playbook]
related: []
---

# Entry wedges

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://content.exein.io/scan · 05-projects/complete-your-brain/history.md -->

**A deal with Exein starts on the maker's own firmware or device: a scan of one image that shows the flaws an attacker can reach, a proof of concept on their own board, or the kit for the CRA's 24-hour report.** Custom wedges cost Exein an engineer's hours on one account; the standard wedge costs nothing per account once written.

## Custom wedges, made for one account

### Your firmware, scanned

<!-- source: https://content.exein.io/scan · https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c · https://www.exein.io/blog/embedded-world-2026-innovation-compliance-connected-devices -->
| Item | Value |
|---|---|
| What it is | The maker shares the image of one device's firmware, and Exein Analyzer returns its components, the flaws an attacker can reach on it and a compliance snapshot, walked through in a session with an Exein engineer: the free scan Exein offered at Embedded World 2026 and on the AWS Marketplace, made permanent |
| For whom | The head of product security of [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Segment A]], with a release due for a market under the CRA |
| Why saying no feels stupid | One file they already have, no agent and no access to their systems, and a report on their own product they keep |
| What is handed back | The SBOM of the image, the findings ranked by whether they can be reached, "buffer overflows, unsafe dependencies, and outdated third-party libraries" among them, a roadmap for CRA compliance and a summary report by email |
| The gap it leaves open | Every next release, the fixes inside their build and the evidence kept current, which the Analyzer subscription answers |
| What it costs us | One Analyzer run and an engineer's hour on the session; the maker gives a firmware image and a name |

### Your board, attacked

<!-- source: https://content.exein.io/hubfs/CRA%20-%20The%20complete%20guide%20%7C%20Feb%2026.pdf · https://www.exein.io/blog/whats-happening-with-the-fridge-hacks-across-europe -->
| Item | Value |
|---|---|
| What it is | [HYPOTHESIS] The free proof of concept Exein offers, run as a test: on one of the maker's own boards, Exein replays the attack of the November 2026 freezer hacks and a common exploit, first with the agent off and then with Exein Runtime on, and measures the agent's memory and CPU on that hardware |
| For whom | The embedded software lead and the head of product security of [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|Segment B]] and [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|Segment C]], with a device family in the field or a machine about to ship |
| Why saying no feels stupid | A board they already have, a result on their own hardware, and the numbers their engineers would ask for anyway |
| What is handed back | Which commands ran and which were refused at the kernel, the trace of each, and the footprint and CPU measured on their board |
| The gap it leaves open | The rest of the fleet and every device shipped after, which Exein Runtime answers per device |
| What it costs us | An engineer's day on the board, and the POC Exein already offers free of charge |

## Standard wedges, the same for everyone

### The CRA 24-hour kit

<!-- source: https://campaign.exein.io/the-essential-guide-to-cra · https://cra.exein.io/ · https://content.exein.io/hubfs/CRA%20-%20The%20complete%20guide%20%7C%20Feb%2026.pdf -->
| Item | Value |
|---|---|
| What it is | [HYPOTHESIS] Exein's CRA guide and the 16-question FAQ of cra.exein.io, with what they lack: the early warning, notification and final report templates for the 24-hour, 72-hour and 14-day deadlines, and a checklist that tells a product's class under the CRA |
| For whom | Every maker that sells connected products into the EU, at the moment it prepares its first report or classifies a product |
| Why saying no feels stupid | A duty in force since 2026-09-11, templates to file the same day, free |
| What is handed back | The guide, the three report templates, the classification checklist, and a list of the evidence each report needs from the device |
| The gap it leaves open | The facts the templates ask for, what happened on the device and when, which Exein Runtime records |
| What it costs us | Writing the templates once and keeping them current with ENISA's guidance; each taker fills the guide's form |

## Related documents

- [[02-wiki/02-demand-generation/01-context/03-outbound/signal-to-outreach.md]], which wedge reaches which account, on which signal
- [[02-wiki/02-demand-generation/01-context/01-motion/account-prioritization.md]], the tier each wedge is offered to
- [[02-wiki/02-demand-generation/01-context/01-motion/prospect-experience.md]], the moment each wedge is given
- [[01-foundations/03-offer/packaging.md]], the paid offer each gap leads to

<!-- CTA -->
---

## Want a wedge run on your own company?

gaja runs two of these wedges on your company: an audit of your CRM or of your call archive, and a reading of your site the way an AI agent reads it. The report is yours to keep. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
