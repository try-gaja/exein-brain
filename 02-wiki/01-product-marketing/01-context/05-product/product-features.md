---
status: emergent
scope: company
description: "What the product does, feature by feature, and how it runs"
last-reviewed: 2026-11-26
tags: [product]
related: []
---

# Product features

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/platform/exein-runtime · 05-projects/complete-your-brain/history.md -->

**Exein is a security platform built into the firmware and the build of a connected device: Runtime blocks attacks on the device in the field, and Analyzer finds and fixes the firmware's vulnerabilities before release.**

## Features

<!-- source: https://www.exein.io/platform/exein-runtime · https://www.exein.io/platform/exein-analyzer · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices · https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · https://www.exein.io/partners · https://www.exein.io/blog/java4shell-containing-cve-2026-114938-while-you-patch-the-jvm -->
| Feature | What it does for the buyer |
|---|---|
| Kernel-native blocking | Stops an attack on the device before it executes, at the kernel on eBPF, in an agent written in Rust for constrained hardware |
| The runtime agents family | One platform across Linux, RTOS, ESP32-IDF and Zephyr devices, the Zephyr agent in tens of kilobytes, in public beta and detection only |
| Fleet-wide threat intelligence | "Automatically monitor, block and trace incidents across your fleet" |
| Audit-ready incident evidence | Forensic reconstruction and compliance reports drawn from the runtime data, the cause of each incident written by Exein's language models |
| SOC and SIEM export | Incidents sent to the maker's own SOC, SIEM and SOAR through APIs and webhooks, with authenticated devices and encrypted traffic |
| Binary analysis and SBOM | Analyzer reads the firmware image, Linux, RTOS, Docker, UEFI or Android, with no agent or SDK |
| Reachability scoring | Ranks each vulnerability by whether it can be exploited on the device, with language-model filtering |
| Remediation in the build | Fixes proposed inside Yocto, Buildroot and CI/CD, and Exein Ray explaining each finding, each change waiting for approval |
| CRA evidence mapping | The findings mapped to the requirements of the Cyber Resilience Act |
| Photon on servers | Kernel-level policies on Linux hosts, containers and Kubernetes, loaded while the workload runs |

## How it works

<!-- source: https://www.exein.io/platform/exein-analyzer · https://www.exein.io/blog/introducing-the-zephyr-agent-runtime-monitoring-for-small-devices · https://www.exein.io/partners -->
1. Scan the firmware in the build with Analyzer: the SBOM and the vulnerabilities ranked by whether they can be reached.
2. Fix what can be exploited from the remediation proposed in Yocto or CI/CD, and export the CRA evidence.
3. Build the Runtime agent into the firmware.
4. Each device in the field monitors and blocks on its own; the incidents arrive in the Runtime console or the maker's SIEM.
5. Use the Runtime data for the incident reports the regulator asks for.

Exein says its runtime is "Deployed in days, not months".

## Related documents

- [[01-foundations/03-offer/offerings.md]], the offers built on these features
- [[01-foundations/03-offer/packaging.md]], which plan includes which feature
- [[01-foundations/03-offer/differentiators.md]], why the product beats the alternatives
- [[02-wiki/01-product-marketing/01-context/01-messaging/use-cases.md]], the situations the product is bought for
