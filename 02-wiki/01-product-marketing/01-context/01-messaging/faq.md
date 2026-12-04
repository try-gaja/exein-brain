---
status: emergent
scope: company
description: "The questions that decide a first conversation"
last-reviewed: 2026-11-26
tags: [marketing]
related: []
---

# FAQ

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/platform · 05-projects/complete-your-brain/history.md -->

**The questions a device maker asks before a first call with Exein, answered from what the company publishes.**

<!-- source: https://www.exein.io/platform · https://photon.exein.io/ · https://www.exein.io/platform/exein-analyzer · https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · https://www.exein.io/partners · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices · https://cra.exein.io/ -->
| Question | Answer |
|---|---|
| Why not the network security we already run? | A network tool watches the traffic around the device; Exein runs on the device and blocks a process or a command before it executes, "from the network to the edge", where the tools that detect and respond fire an alert after the attack ran |
| How is it different from a firmware or code scanner? | Analyzer reads the binary that ships, "Binary analysis catches what source code scanning misses", ranks each flaw by whether it can be reached and maps it to the CRA; Runtime then protects the same firmware once it is in the field |
| Who on our side runs it? | The firmware engineers act on Analyzer's findings in their build, the product security team watches the fleet in the Runtime console or its own SIEM, and the compliance team takes the CRA evidence |
| What do we need in place to start? | For Analyzer, the build: it runs in Yocto, Buildroot or the CI/CD pipeline with no agent; for Runtime, the agent built into the firmware, and the Exein layer already sits in every Yocto build from Release 5.0. Exein says the runtime is "Deployed in days, not months" |
| Is our data safe? | Devices are authenticated and the traffic between device and platform is encrypted; the platform runs as a service exchanging information with each device. The site names no certification |
| Does the Cyber Resilience Act apply to us? | It "applies to any company that manufactures or develops products with digital elements", and a maker that fails it faces a fine between €5M and €15M, or 1% to 2.5% of global turnover, whichever is higher |

## Related documents

- [[01-foundations/03-offer/differentiators.md]], why the company beats each alternative
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], what buyers do instead
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the customers it declines
