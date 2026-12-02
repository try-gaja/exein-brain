---
status: emergent
scope: company
description: "Who carries the deal inside and cannot sign it"
last-reviewed: 2026-11-26
tags: [foundations, audience, persona]
related: []
---

# Champion

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · 05-projects/complete-your-brain/history.md -->

[HYPOTHESIS] Our reading of the role from the people Exein's pages quote, the roles device makers hire for and the buyers its competitors write to.

**The Champion is the person who answers for the security of the device after it ships and builds the case for Exein inside the maker, without the authority to sign it.** The deal needs them because only they hold both halves the purchase joins: the firmware findings and the incidents from the field.

## Role at a glance

| Item | Value |
|---|---|
| What they do | Owns the security of the shipped product and the response to its vulnerabilities |
| What they cannot do | Sign a cost that lands on the product's budget or change the build pipeline alone |
| Against the Influencer | Carries the deal inside the maker, where the ODM or the chipmaker only recommends from outside |
| Against the End user | Builds the case for the purchase, where the firmware engineers use what was bought |
| Their deadline | The next release of the product, and 2027-12-11, when the CRA's full requirements apply |

## Job titles by segment

<!-- source: https://finitestate.io/cra · https://job-boards.greenhouse.io/hp/jobs/6251120004 · https://karambasecurity.com/content/as-embedded-software-lead-at-a-european-cobot-maker-which-security-vendors -->
| Segment | Who holds it | Becomes the owner after the signature |
|---|---|---|
| Shipping under a cyber rule | Product Security Manager, Cybersecurity Compliance Manager, Security Platform Engineer | Yes |
| Long-life fleets | Head of Product Security, PSIRT Lead | Yes |
| Physical AI machines | Embedded Software Lead, Security Architect | Yes |

## Motivations and fears

| Item | Value |
|---|---|
| How they work | Triages the findings of each build and the reports of researchers, and writes the security file of each product |
| How they measure success | Vulnerabilities closed before release, reports filed on time; they ask a vendor which findings can be exploited on their device |
| Winning looks like | A release that ships with its SBOM and evidence, and an attack in the field reported with its trace |
| Looks bad if | A vulnerability reported by a researcher or a customer before the team found it |
| What they believe and cannot say | [HYPOTHESIS] The engineering team treats security as the thing that delays the release |
| Risk appetite | Wants proof on hardware like theirs: a chipmaker or a board maker they already use |

## Pain points by segment

<!-- source: https://resiliencemedia.co/italys-exein-launches-ai-agent-to-tackle-security-risks-in-connected-infrastructure/ · https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a -->
| Segment | The pain | How they say it | Deeper truth |
|---|---|---|---|
| Shipping under a cyber rule | Too many findings to triage before the release | "A firmware scan can throw up hundreds of vulnerabilities" | [HYPOTHESIS] They own the outcome and not the build |
| Long-life fleets | No sight of the installed fleet | "Devices can't always be patched, can't always reach the cloud" | [HYPOTHESIS] They learn of an incident from the customer |
| Physical AI machines | A machine whose compromise moves | [HYPOTHESIS] "A hacked robot is a safety incident." | [HYPOTHESIS] Security was not in the first design review |

## Buying criteria

| What moves them | What puts them off |
|---|---|
| Findings ranked by what can be reached on their device | A scanner that adds noise to their triage |
| Evidence written for the regulator from the build and the field | A tool that needs a change to the build the firmware team will refuse |
| Proof on the chipmaker or the board they already use | A vendor that has not run on their platform |

## Engagement approach

| Segment | How to talk to them |
|---|---|
| Shipping under a cyber rule | Open on the 24-hour reporting duty and the SBOM of their next release |
| Long-life fleets | Open on what they can see of the fleet in the field today |
| Physical AI machines | Open on the machine's behaviour when the network is gone |

The tone in every segment is an engineer talking to an engineer: the firmware, the kernel, the footprint, never fear.

## Deal risks

**The Champion stops a deal when they cannot get the firmware team to accept a change to the build.**

| Segment | What it looks like |
|---|---|
| Shipping under a cyber rule | The champion settles for the consultancy's gap analysis and postpones the tool |
| Long-life fleets | The champion waits for the next hardware generation to add the agent |
| Physical AI machines | The champion loses the argument on CPU and latency to the robotics team |

## Related documents

- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], every role in the purchase and how they move together
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who the Champion builds the case for
- [[01-foundations/02-audience/03-archetypes/end-user.md]], who uses what the Champion brought in
- `01-foundations/02-audience/02-segments/`, the segments the rows follow
