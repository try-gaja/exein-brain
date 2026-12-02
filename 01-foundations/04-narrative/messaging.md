---
status: emergent
scope: company
description: "The points the company makes, in five parts"
last-reviewed: 2026-11-26
tags: [foundations, narrative]
related: []
---

# Messaging

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/blog/whats-happening-with-the-fridge-hacks-across-europe · 05-projects/complete-your-brain/history.md -->

**Connected devices now act on machines and fall under cybersecurity law, and Exein lets their makers secure them from inside the firmware, from the build to the field.**

## Market and problem

- **Market insight.** "For years, attacks on physical equipment were too complex and too costly to be worth attempting at scale. Connected devices now share much of the same standard software, and AI is lowering the effort needed to analyze them." The EU Cyber Resilience Act turns the maker's responsibility for them into a legal obligation.
- **Status quo.** The maker patches what can still be patched, the operator takes management interfaces off the internet and watches the network, and a scanner and a consultancy prepare each audit.
- **Problem.** Network controls "verify who is connecting, not what they are asking the device to do", and many devices no longer receive updates, so a shipped device runs whatever command reaches it, [[01-foundations/01-identity/problem.md]].
- **Consequence.** In November 2026 freezers in more than 100 European stores were heated to 50°C overnight; some stores lost more than €130,000, and Intermarché's parent counted its losses in the tens of millions. Under the CRA, a late report on an exploited flaw risks fines up to €15M or 2.5% of worldwide turnover.

## Target customer

The makers of connected and Physical AI devices, OEMs and the ODMs that build for them, [[01-foundations/02-audience/01-icp/icp.md]].

<!-- source: https://content.exein.io/scan · https://www.exein.io/blog/reinventing-iot-security-how-exein-runtime-protects-embedded-devices · https://www.exein.io/industries/robotics -->
| Segment | The situation they recognise | What makes the problem tangible |
|---|---|---|
| Shipping under a cyber rule | A release due for a market under the CRA, a scan full of findings and no evidence file | The 24-hour reporting duty in force since 2026-09-11 |
| Long-life fleets | A fleet installed for years that no patch reaches in time | An attack on a customer's site, as the freezer attacks of November 2026 |
| Physical AI machines | A machine that runs a model and moves, shipped on a stock operating system | A customer's security review that holds the deployment |

- **The progress they want.** Devices that defend themselves in the field, and the proof of it ready for the regulator and the customer.
- **Buying triggers.** A release for a market under a cybersecurity rule; an attack on devices like theirs in the news; a new product generation or compute platform; a tender or a procurement review that asks for device-level security.

## Competitive alternatives

The alternatives in full are on [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]].

| Cluster | What they do | Where it falls short |
|---|---|---|
| Do nothing | Patch after a report, take interfaces off the internet | It "does not address the underlying problem": many devices no longer receive updates |
| Do it yourself | SELinux or AppArmor on the device, the Yocto CVE check and EMBA in the build, an engineer to triage | Hardening a root user can undo, findings no one ranks, no data from the field |
| Allocate budget | The operator's network platform such as Claroty, a firmware scanner such as Finite State, a device agent such as Karamba, a CRA consultancy | The network sees who connects, the scanner stops at the release, the consultancy ends with the audit |

- **The comparison that matters.** Whether the protection runs inside the device and is already in the maker's build, or sits outside it and arrives after the design.

## Product and capabilities

Exein is embedded runtime security, [[01-foundations/04-narrative/positioning.md]].

<!-- source: https://www.exein.io/platform/exein-runtime · https://www.exein.io/platform/exein-analyzer -->
| Capability | What the customer gets | How the company does it |
|---|---|---|
| Find what can be exploited | The findings that matter on their device and the CRA evidence of each build | Binary analysis, SBOM, reachability scoring and remediation inside Yocto, Buildroot or CI/CD |
| Stop attacks before they execute | A device that refuses an action outside its normal behaviour, offline too | Kernel-native enforcement on eBPF, agents in Rust from microcontrollers to Linux servers |
| Prove what happened | "Audit-ready incident evidence" for every incident in the field | Fleet telemetry, forensic reconstruction and a cause written by language models, exported to the SIEM |

- **How it works for the customer.** Before release, Analyzer scans the firmware in the build. In the field, the agent blocks and records on each device. After an incident, the evidence is ready for the regulator's report.

## Value and reasons to believe

**Fewer exploitable flaws shipped, attacks stopped on the device, and the regulator's report written from the product's own data,** [[01-foundations/04-narrative/uvp.md]].

| Functional benefit | What changes in their work |
|---|---|
| Fewer findings to triage | Engineers fix the flaws an attacker can reach and drop the rest |
| Releases on time under the CRA | The evidence is written by the build, never assembled before the audit |
| Attacks contained on the device | An exploit that lands before the patch is refused at the kernel |

<!-- source: https://www.exein.io/platform/exein-runtime · https://www.exein.io/blog/whats-happening-with-the-fridge-hacks-across-europe -->
- **Emotional and social benefits.**
  - **Confidence**: a release signed off knowing what an attacker can reach.
  - **Reputation**: "Built by you, trusted by your customers, secured by Exein".
  - **Control**: a fleet that answers to its maker, wherever it is installed.

<!-- source: https://www.kontron.com/en/media/news/kontron-and-exein-announce-strategic-partnership-to-build-a-safer-digital-world · https://genio.mediatek.com/blog/exein-runtime · https://www.embedded-world.de/en/knowledge/2026/03/winner-embedded-awrd-2026 · https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai -->
- **Reasons to believe.**
  - Kontron makes Exein a standard feature of KontronOS for its 3,000 customers, and MediaTek verified Exein Runtime on Genio, both in their own releases.
  - Exein Analyzer won the Embedded Award 2026 for Safety and Security, chosen among 27 nominated products.
  - The installed base sees about 5,000 new attacks a week across two billion devices.

<!-- source: https://images.nuernbergmesse.de/files/ff885c02-a84a-a7a4-682c-f140e9818842.pdf · https://www.ithome.com.tw/news/175206 · https://www.exein.io/platform -->
[HYPOTHESIS] No company page answers an objection; these are our reading of the objections the product's facts answer.

| Objection | Response |
|---|---|
| "It will not fit our device." | Agents run from ESP-IDF and Zephyr microcontrollers to Linux back to kernel 2.6.37, and the footprint was cut by about 70% to fit an ASPEED BMC chip |
| "We cannot change our build now." | Analyzer runs inside Yocto or Buildroot with no agent, and the Exein layer already sits in every Yocto build from Release 5.0 |
| "Our customers already run network security." | The network verifies who connects; Exein checks what the device is asked to do |
| "Nobody has reviewed you." | Kontron and MediaTek, the platforms the maker builds on, published their own validation of Exein |

- **Cost of inaction.** The CRA's reporting duty already covers products on the market, so every device shipped without protection is a device whose incident the maker must report without data from it.

## Related documents

- [[01-foundations/04-narrative/positioning.md]], the position these points render
- [[01-foundations/04-narrative/uvp.md]], the value proposition and the promise
- [[01-foundations/01-identity/problem.md]], the problem in full
- [[01-foundations/02-audience/01-icp/icp.md]], who the target customer is, as criteria
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], the alternatives in full

<!-- CTA -->
---

## Want your messaging written in your buyers' words?

The five parts above are written from what the company publishes. Your calls hold the words your buyers use for the problem, the alternatives they named and the objections that came back.

gaja reads your calls and your won deals and rewrites each part with them, so every message your team sends starts from the same points. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
