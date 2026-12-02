---
status: emergent
scope: company
description: "Before and after, told through named people"
last-reviewed: 2026-11-26
tags: [marketing]
related: []
---

# User stories

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md -->

**Three moments of a working week, each told twice, today and once Exein is in place: a release due for the EU with a scan full of findings, a flaw disclosed in a controller installed at hundreds of sites, and a customer's security review before a robot fleet ships.** The cast is one: Marta Keller heads product security at a maker of connected heating systems, Tomás Ferreira runs firmware for a maker of rail and HVAC controllers, and Aiko Tanaka is CTO of a maker of autonomous mobile robots. [HYPOTHESIS] Built by us on the first use case of each segment.

## Tuesday, the release for the EU is due on Friday

| Before | After |
|---|---|
| Marta, head of product security, has the release of the new heat pump controller due on Friday for the EU market | Marta, the same Tuesday, the same release |
| She runs the open-source scanners on the build and gets a list of 400 findings | Analyzer ran on Monday night's build inside Yocto, with no change to the pipeline |
| She and two firmware engineers go through them one by one, guessing which ones can be reached | The list is ranked: the findings an attacker can reach on this device come first, eleven of them, each with its fix |
| She copies the open ones into the spreadsheet the consultancy asked for the CRA file | The CRA evidence for the release is already mapped, the SBOM attached |
| By Thursday night half the list is still unread, and she signs the release with a note to herself | By Wednesday the eleven are fixed and the release goes on Friday |
| A release shipped on hope, and a file she could not defend in an audit | She goes into the audit with the file the build wrote |

## Monday, a flaw is disclosed in a component of the installed controllers

| Before | After |
|---|---|
| Tomás, embedded software lead, reads that a flaw in a common Linux component is being exploited, and his controllers run it at hundreds of sites | Tomás, the same Monday, the same flaw |
| He asks the PSIRT which firmware versions are in the field, and nobody knows for each site | The Runtime console lists every device and its firmware, from the agent each one runs |
| He prepares a patch campaign that will reach the sites over the next weeks, and some never | He prepares the same patch, with no rush |
| He asks the operators to tighten their firewalls and hopes | On each controller the agent refuses any command outside the device's normal behaviour, offline too |
| On Thursday an operator calls about a controller that rebooted at night | On Thursday the console shows two attempts blocked at the kernel, with their trace, which he sends to the operator before it calls |
| Weeks of exposure he cannot see, and a customer who learns first | He is the maker who tells his customers what happened on their sites |

## Wednesday, the customer's IT team reviews the robot before deployment

| Before | After |
|---|---|
| Aiko, CTO, has twenty robots due at a customer's plant, and the plant's IT team sends a security questionnaire | Aiko, the same Wednesday, the same twenty robots |
| The robots run a stock Ubuntu with ROS 2, hardened with AppArmor | The robots run the edge AI computer they chose, with Exein validated on it |
| The questionnaire asks what stops a compromised process from moving the robot, and the honest answer is a root user could disable the hardening | Photon enforces the robot's policy in the kernel, and the answer is that no action outside it executes |
| Her engineers spend the week writing answers in place of shipping | Her security architect answers from the platform's documentation in an afternoon |
| The deployment slips to the next month | The robots ship on the date in the contract |
| A deal held by a question she could not answer | She sells to the next plant with the same answer |

## Related documents

- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situation each story tells as a scene
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the persona and the value each story carries
- [[02-wiki/01-product-marketing/01-context/02-personas/README.md]], who the people in the stories are

<!-- CTA -->
---

## Want a story for every use case?

gaja reads your calls and writes a before and after for each use case, set in your customer's working day. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
