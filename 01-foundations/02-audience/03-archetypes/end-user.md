---
status: emergent
scope: company
description: "Who uses the product every day after the signature"
last-reviewed: 2026-11-26
tags: [foundations, audience, persona]
related: []
---

# End user

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · 05-projects/complete-your-brain/history.md -->

[HYPOTHESIS] Our reading of the role from the product pages, the three teams the Ray article names and the job ads of device makers.

**The End user is the engineer who works in Exein every day: the firmware engineer in Analyzer's findings, the product security engineer in the Runtime console; they have no part in the price or the contract.** Their adoption decides the renewal, because a scanner nobody triages and a console nobody watches are cut at the first budget review.

## Role at a glance

| Item | Value |
|---|---|
| What they do | Fixes the findings in the build and follows the incidents from the field |
| What they cannot do | Choose the tool or sign its cost |
| Against the Champion | Uses the tool every day, where the champion answers for the outcome |
| Against the Technical gate | Works inside the tool once it is in, where the technical gate decides whether it gets in |
| Against the owner after the signature | Acts on findings and incidents, where the owner runs the tool and reports on it |
| Their deadline | The release date of the build they are fixing |

## Job titles by segment

<!-- source: https://job-boards.greenhouse.io/hp/jobs/6251120004 · https://medtronic.wd1.myworkdayjobs.com/en-US/MedtronicCareers/job/Sr-Product-Security-Engineer---Embedded-IoT_R79961-1 · https://jobs.neura-robotics.com/offer/cybersecruity-engineer-embedded-rob/489cae6e-cefe-4698-9fcb-f111e7d2702d -->
| Segment | Who holds it | Becomes the owner after the signature |
|---|---|---|
| Shipping under a cyber rule | Firmware Engineer, Embedded Software Engineer, Security Platform Engineer | No |
| Long-life fleets | Product Security Engineer, Embedded IoT security engineer | Yes, in a small team |
| Physical AI machines | Robotics Software Engineer, Cybersecurity Engineer for embedded and robotics | No |

## Motivations and fears

| Item | Value |
|---|---|
| How they work | In the build pipeline and the ticket queue: a finding is a ticket against a release |
| How they measure success | Findings closed and builds that pass; they ask a vendor how many of its findings are real |
| Winning looks like | A build that passes with nothing left to triage by hand |
| Looks bad if | A release held for a finding they could not explain |
| What they believe and cannot say | [HYPOTHESIS] Most findings of a scanner do not matter on their device |
| Risk appetite | Tries open-source tools first, Pulsar, EMBA, Falco, before a vendor's |

## Pain points by segment

<!-- source: https://resiliencemedia.co/italys-exein-launches-ai-agent-to-tackle-security-risks-in-connected-infrastructure/ · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance -->
| Segment | The pain | How they say it | Deeper truth |
|---|---|---|---|
| Shipping under a cyber rule | Hand triage of every finding | "leaving engineers to work out which an attacker could actually exploit" | Reachability is what the scanner does not tell them |
| Long-life fleets | Security software that does not fit | "little room for heavyweight security software" | The device was sized for its function alone |
| Physical AI machines | An agent in the robot's real-time path | [HYPOTHESIS] "It cannot slow the control loop." | [HYPOTHESIS] They own performance before security |

## Buying criteria

| What moves them | What puts them off |
|---|---|
| Findings ranked by reachability, with the fix proposed in their own build | A list of CVEs with no context |
| Runs in Yocto, Buildroot or their CI with no agent to maintain | A new console to watch beside their own tools |
| Incidents sent into the SIEM they already use | An agent that costs CPU or memory they do not have |

## Engagement approach

| Segment | How to talk to them |
|---|---|
| Shipping under a cyber rule | Show Analyzer on their own firmware image: the findings that are real |
| Long-life fleets | Show the footprint and the agent on their device family |
| Physical AI machines | Show the overhead measured on their compute platform |

The tone in every segment is a demo on their own code or hardware, never slides.

## Deal risks

**The End user ends the relationship by not opening the tool after the first month.**

| Segment | What it looks like |
|---|---|
| Shipping under a cyber rule | Findings left untriaged in Analyzer while the team uses its old scanner |
| Long-life fleets | The Runtime console unread, incidents unseen |
| Physical AI machines | The agent switched off in the field to save CPU |

## Related documents

- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], every role in the purchase and how they move together
- [[01-foundations/02-audience/03-archetypes/champion.md]], who brought the product in
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who bought it
- `01-foundations/02-audience/02-segments/`, the segments the rows follow
