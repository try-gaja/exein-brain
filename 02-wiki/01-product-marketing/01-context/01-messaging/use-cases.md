---
status: emergent
scope: company
description: "The situations in which the company gets bought"
last-reviewed: 2026-11-26
tags: [gtm]
related: []
---

# Use cases

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md -->

[HYPOTHESIS] Built by us from the segment pages, one per row of the messaging matrix: Exein publishes one case study, Daikin's, with no figure.

**A use case describes the device maker and its situation; the selling proposition paired with it describes the person inside that maker and what Exein says to them.**

## Shipping under a cyber rule

### Ship the release with its CRA evidence

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Shipping under a cyber rule]], connected products sold under a cybersecurity law |
| Description | A maker of connected building and industrial products sells into the EU, with a firmware release every quarter on the chipmaker's BSP |
| Scenario | The head of product security runs the open-source scanners on each build, triages a long list of findings with the firmware team by hand, and assembles the CRA file before the audit |
| Desired outcomes | Each release ships with its SBOM, the reachable flaws fixed and the CRA evidence written |
| Business drivers | The CRA's 24-hour reporting duty since 2026-09-11, full requirements from 2027-12-11 |
| Business impact | Releases kept on their date, and the CRA's fines avoided |
| Complexity | The head of R&D signs on the head of product security's case; weeks of evaluation on one product's firmware; the way in is the compliance deadline or the ODM that already ships Exein |

### Add security without changing the build

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Shipping under a cyber rule]], connected products sold under a cybersecurity law |
| Description | A maker whose firmware team guards its Yocto pipeline and refuses tools that change it before a release |
| Scenario | Product security asks for a scanner in the build; the embedded software lead postpones it to after the release freeze |
| Desired outcomes | Security in the build with no change to how the team builds |
| Business drivers | A release freeze that collides with the compliance deadline |
| Business impact | Security work moved out of the release's critical path |
| Complexity | The embedded software lead decides as the technical gate; Analyzer needs no agent and the Exein layer is already in Yocto 5.0 |

### Report an attack within 24 hours

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Shipping under a cyber rule]], connected products sold under a cybersecurity law |
| Description | A maker with products already on the EU market and no data from them once they ship |
| Scenario | An exploited flaw in a common component is published; the head of R&D asks which products are hit and what to report, and nobody can answer from the field |
| Desired outcomes | An early warning filed within 24 hours, from what the devices recorded |
| Business drivers | The CRA's duty covers products already sold |
| Business impact | A report on time in place of a fine tied to worldwide turnover |
| Complexity | The head of R&D signs; Runtime has to be in the next firmware of each product line |

## Long-life fleets

### Protect the installed fleet before the patch

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|Long-life fleets]], equipment installed in infrastructure for years |
| Description | A maker of HVAC controllers, rail telematics or energy equipment with thousands of devices installed at its customers' sites |
| Scenario | A flaw is disclosed; the PSIRT prepares a patch campaign that reaches the sites in weeks, and some devices never receive it |
| Desired outcomes | Devices that refuse a command outside their normal behaviour while the patch waits |
| Business drivers | Attacks on devices like theirs, as the freezers heated to 50°C in more than 100 European stores in November 2026 |
| Business impact | Incidents at customers' sites avoided, and the liability that lands on the maker's name |
| Complexity | The VP of engineering of the product line signs; the longest validation, on the hardware and against the operator's requirements |

### See the fleet before the customer calls

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|Long-life fleets]], equipment installed in infrastructure for years |
| Description | A maker that hears of an incident on its equipment from the operator who runs it |
| Scenario | The operator's network tool flags traffic; the maker's service team learns of it days later and has no record from the device |
| Desired outcomes | Every incident on every device, with its trace, in the maker's own console or SIEM |
| Business drivers | Operators that write device-level security into tenders and contracts |
| Business impact | Faster answers to the operator, and the incident evidence its rules ask for |
| Complexity | The product security engineer uses it daily; the PSIRT owns it after the signature |

### Protect the devices already shipped

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|Long-life fleets]], equipment installed in infrastructure for years |
| Description | A maker whose installed controllers run an old Linux kernel or an RTOS, with little memory left |
| Scenario | Every security tool asked for more memory than the controller has, so the line shipped without one |
| Desired outcomes | An agent that fits the existing device in its next firmware |
| Business drivers | A product line that stays in the field for years under new rules |
| Business impact | Protection for the installed base, where only the next hardware generation was possible before |
| Complexity | The embedded software lead validates the footprint on each device family |

## Physical AI machines

### Keep the machine from acting on a compromised command

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|Physical AI machines]], devices that run a model and act |
| Description | A maker of autonomous mobile robots on ROS 2 and embedded Linux, shipping its first batches to factories |
| Scenario | The robot runs a stock Ubuntu image hardened with AppArmor; the customer's security review asks what stops a compromised process from moving the robot |
| Desired outcomes | Any action outside the robot's policy refused at the kernel before it executes, offline too |
| Business drivers | The customer's security review before deployment, and the IEC 62443 and EU AI Act requirements ahead |
| Business impact | Deployments that pass the customer's review on the first round |
| Complexity | The CTO signs; the robotics software team validates CPU and latency on the platform |

### Decide security once, with the platform

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|Physical AI machines]], devices that run a model and act |
| Description | A maker choosing the edge AI computer for its next machine, on NVIDIA Jetson or Intel |
| Scenario | Security is left for after the platform choice, and later means another integration on a frozen design |
| Desired outcomes | A platform that comes with security validated on it |
| Business drivers | The platform decision for the next product generation |
| Business impact | No separate security integration in the product's schedule |
| Complexity | The CTO decides with the platform maker, AAEON, OnLogic or ASRock Industrial |

### Watch the robots and the servers behind them as one fleet

| Field | What it says |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|Physical AI machines]], devices that run a model and act |
| Description | A maker that runs fleet management servers and AI agents for the robots it ships |
| Scenario | The servers have one security tool, the robots another or none, and the security architect reconciles both by hand |
| Desired outcomes | One runtime and one console across the machines, the servers and the agents |
| Business drivers | AI agents that act on the fleet from the servers |
| Business impact | One tool and one team for the fleet in place of two |
| Complexity | The security architect uses it daily; it is sold as the server line beside the device line |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the row each case stands behind
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], each case told as a scene
- [[01-foundations/01-identity/problem.md]], the problem every case is an instance of
- [[01-foundations/03-offer/differentiators.md]], why the company wins each case

<!-- CTA -->
---

## Want your use cases written from the customers you won?

gaja writes each use case from a deal you closed, in the words that customer used on the calls, with the go-to-market engineering method we run on our own brain and on the brains we build for our customers. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
