---
status: emergent
scope: company
description: "What the company is, does and is not"
last-reviewed: 2026-11-26
tags: [foundations, identity]
related: []
---

# Identity

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/about · 05-projects/complete-your-brain/history.md -->

## What it is

Exein makes the security software that device makers build into the firmware of their connected and Physical AI devices, so that each device blocks an attack on itself, from industrial Linux systems down to microcontrollers. [HYPOTHESIS] The plain sentence is our reading of the About page, which calls Exein "a global leader in Physical AI cybersecurity".

## What it does

<!-- source: https://www.exein.io/platform/exein-runtime · https://techcrunch.com/2026/09/15/new-italian-unicorn-exein-rides-the-physical-ai-wave/ -->
The maker builds an Exein Runtime agent into its firmware, on Linux, RTOS, ESP32 or Zephyr devices: written in Rust on eBPF, it blocks a process or a command outside the device's normal behaviour before it runs, on a device that has to defend itself "regardless if they are connected to a secure network or not", and sends each incident with its forensic trail to the Exein console or to the maker's own SIEM.

<!-- source: https://www.exein.io/platform/exein-analyzer -->
Before release, Exein Analyzer scans the firmware binary inside the Yocto, Buildroot or CI/CD build, with no agent: it lists the components, ranks each vulnerability by whether it can be reached, proposes the fix and maps the findings to the evidence the EU Cyber Resilience Act asks for.

<!-- source: https://www.exein.io/blog/java4shell-containing-cve-2026-114938-while-you-patch-the-jvm · https://photon.exein.io/ -->
The same runtime, in its Photon agents at the Linux kernel, protects servers, containers, Kubernetes and AI agents, capping what an attacker's code can do on a host while its patch waits.

## What it is not

<!-- source: https://www.exein.io/platform -->
- **Not network security.** "Move your Physical AI security from the network to the edge." It protects the claim that the defence runs on the device itself, whatever reaches it, against the tools that watch the traffic between devices.

<!-- source: https://photon.exein.io/ -->
- **Not detect and respond.** "Most runtime security is built to detect and respond. An attack happens, an alert is fired and a team reacts. This model accepts compromise as a phase." It protects blocking before execution, against the tools that alert a team after the attack ran.

<!-- source: https://www.exein.io/platform/exein-analyzer -->
- **Not a source-code scanner.** "Binary analysis catches what source code scanning misses." It protects Analyzer's reading of the firmware as it ships, against the scanners a developer runs on the code.

<!-- source: https://www.linkedin.com/posts/exein_exein-partners-with-grinn-to-build-security-activity-7525475218426060800-_UeH · https://www.exein.io/platform -->
- **Not a layer added after the product ships.** "Security can no longer be added after the fact: it has to be designed in." It protects the route through the chip and board makers, Yocto, MediaTek Genio and Grinn, that put Exein in the device at design time.

## Company facts

<!-- weight: 0.9 | source: https://www.exein.io/about -->
- Legal entity: Exein S.p.A., VAT number IT14881441001, Rome.

<!-- source: https://www.exein.io/about -->
- Founded: 2018, in Rome, by Gianni Cuozzo, its CEO.

<!-- source: https://www.exein.io/ · https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai · https://www.exein.io/careers -->
- Offices: headquarters in Rome, offices in Karlsruhe, San Francisco and Taipei, the Asia Pacific headquarters; a legal entity in Japan, with a Tokyo office planned for spring 2027, and South Korea by 2027.

<!-- weight: 0.55 | source: https://www.linkedin.com/company/exein -->
- Team: about 80 people in 12 countries, the LinkedIn company record on 2026-11-26.

<!-- source: https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai -->
- Funding: $270M at a $1.7B valuation, led by Headline with Sofina, Goldman Sachs, the EIB Group and KfW Capital, announced on 2026-09-15 beside a revolving credit facility led by J.P. Morgan; the fifth round since the Series A of 2021, each on [[01-foundations/01-identity/leadership-team.md]].
- Devices: more than two billion connected devices protected at runtime, stated on 2026-09-16, with about 5,000 new attacks a week across them.

<!-- weight: 0.55 | source: https://techcrunch.com/2026/09/15/new-italian-unicorn-exein-rides-the-physical-ai-wave/ · https://www.iotinsider.com/industries/security/exein-raises-270m-to-secure-connected-and-autonomous-devices -->
- Revenue: Asia Pacific drives half of it, Gianni Cuozzo to TechCrunch on 2026-09-15; recurring revenue in the first half of 2026 was four times that of a year earlier.

<!-- source: https://www.exein.io/ · https://techcrunch.com/2026/09/15/new-italian-unicorn-exein-rides-the-physical-ai-wave/ · 05-projects/complete-your-brain/history.md -->
- Markets: global. Europe, where the Cyber Resilience Act sets the rules; the United States, with the US Cyber Trust Mark; Asia Pacific, half of revenue in the CEO's words, run from Taipei, with Japan and South Korea opening.

<!-- source: https://www.exein.io/ · https://pulsar.sh/ -->
- Products: Exein Runtime, with its Photon agents for servers and cloud, and Exein Analyzer, with its Ray agent, each on [[01-foundations/03-offer/offerings.md]]; Pulsar, the runtime security framework it publishes as open source.

## Related documents

- [[01-foundations/01-identity/category.md]], the category the company is filed under
- [[01-foundations/01-identity/leadership-team.md]], who runs it and how it got here
- [[01-foundations/03-offer/differentiators.md]], why it beats the alternatives
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the customers it declines
