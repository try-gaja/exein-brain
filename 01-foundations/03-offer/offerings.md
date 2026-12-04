---
status: emergent
scope: company
description: "Every offer the company has, one record each"
last-reviewed: 2026-11-26
tags: [foundations, offer]
related: []
---

# Offerings

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/platform · 05-projects/complete-your-brain/history.md -->

**Exein sells three offers on one platform.** Exein Runtime protects the device in the field, Exein Analyzer the firmware in the build, and the Photon agents of the same runtime protect the servers, containers and AI agents a company runs; each one is sold after a demo.

### Exein Runtime

<!-- source: https://www.exein.io/platform/exein-runtime · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices · https://aws.amazon.com/marketplace/pp/prodview-5nr3gigtkiuo6 -->
| Field | Value |
|---|---|
| Type | Product, a 12-month subscription delivered as a service, with an agent built into the firmware of each device; agents for Linux, RTOS, ESP32-IDF and Zephyr, the Zephyr one in public beta and detection only |
| Tagline | Protection built into your firmware that blocks a threat on each device before it executes |
| Capabilities | Stops an attack before it executes, at the kernel on eBPF · monitors, blocks and traces incidents across the fleet, the cause of each written by Exein's language models · forensic and compliance reports from the runtime data, in the Exein console or the maker's own SIEM |
| Reason to buy | [HYPOTHESIS] Against a network monitor or a patch-only process, the device refuses an attack that arrives before the patch, connected or not, and the maker holds the incident record the CRA asks it to report; read from the Runtime page and the Zephyr article |
| Status quo | [HYPOTHESIS] The maker ships a firmware update when a flaw is published and learns of an attack in the field from its customer |
| Pain relief | Attacks on shipped devices that nobody saw, and incident reports to the regulator written without data from the device |
| Dream outcome | A fleet in which each device defends itself, and "Audit-ready incident evidence" for every incident |

### Exein Analyzer

<!-- source: https://www.exein.io/platform/exein-analyzer · https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c -->
| Field | Value |
|---|---|
| Type | Product, a 12-month subscription with unlimited firmware scans, run inside the build with no agent or SDK on the device |
| Tagline | "Binary analysis, SBOM generation, and AI-driven remediation built into your build pipeline." |
| Capabilities | Scans the firmware binary and its SBOM across Linux, RTOS, Docker, UEFI and Android · ranks each vulnerability by whether it can be reached, with language-model filtering · proposes the fix inside Yocto, Buildroot or CI/CD and maps the findings to the CRA, the Ray agent explaining each finding and waiting for approval on each change |
| Reason to buy | Against a source-code scanner, it reads what ships, "Binary analysis catches what source code scanning misses"; against a list of CVEs triaged by hand, it ranks what can be exploited and writes the CRA evidence |
| Status quo | [HYPOTHESIS] A scanner report triaged by the firmware team, and a CRA file rebuilt from it by compliance before each audit |
| Pain relief | Releases held by findings that cannot be reached, and compliance evidence assembled by hand |
| Dream outcome | A release that ships with its SBOM, its exploitable flaws fixed and its CRA evidence written |

### Exein Runtime for servers, cloud and AI agents

<!-- source: https://photon.exein.io/ · https://www.exein.io/blog/java4shell-containing-cve-2026-114938-while-you-patch-the-jvm · https://www.businesswire.com/news/home/20260323810047/en/Exein-Unveils-Next-Generation-Runtime-Security-to-Protect-the-AI-Native-World -->
| Field | Value |
|---|---|
| Type | Product, the Photon agents of Exein Runtime at the Linux kernel, one deployment per host, launched at RSA Conference 2026 |
| Tagline | "Photon blocks cyberattacks before execution across physical AI and IoT, autonomous AI agents and cloud and edge infrastructure" |
| Capabilities | Blocks the shell, the attacker's tools, persistence and injection into other processes, through BPF LSM · applies a policy while the workload keeps running, with no restart · limits what a compromised AI agent can do on its host |
| Reason to buy | Against the runtime tools that run in user space and rely on a cloud connection, it enforces "directly inside the kernel" and blocks before execution |
| Status quo | The team patches and restarts as fast as it can, and the hosts it cannot restart yet stay exposed for weeks |
| Pain relief | The window between a disclosed flaw and the patch running on every host |
| Dream outcome | A disclosed flaw that cannot open a shell or reach another process on any host, patched or not |

## Related documents

- [[01-foundations/03-offer/packaging.md]], the plans each offer is sold in
- [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]], what each plan costs
- [[01-foundations/03-offer/differentiators.md]], why the offer beats the alternatives
- [[01-foundations/02-audience/01-icp/icp.md]], who it is for
