---
status: emergent
scope: company
description: "What they do instead of buying, in three groups"
last-reviewed: 2026-11-26
tags: [gtm]
related: []
---

# Alternatives

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.55 | source: https://www.usenix.org/system/files/usenixsecurity26-hu-huancheng.pdf · 05-projects/complete-your-brain/history.md -->

**A device maker that could buy Exein ships its firmware and patches after a flaw is reported, builds its own product security from open-source tools and an engineer it hires, or pays for the job elsewhere: a CRA consultancy or a test lab, a scanner bought per developer, the network platform its own customers run. [HYPOTHESIS] The alternative met most is the in-house product security engineer with open-source scanners, read from the job ads of HP, Medtronic, Bose and five more device makers between August and November 2026.**

## Do nothing

The maker ships the firmware, waits for a flaw to be reported, and fixes it in a later release.

<!-- source: https://www.tenable.com/blog/cybersecurity-snapshot-iot-vendors-fail-at-vulnerability-disclosures-while-cyber-threats-again · https://www.usenix.org/system/files/usenixsecurity26-hu-huancheng.pdf -->
| Form | What it looks like |
|---|---|
| They do not see it as a problem | Only 27% of 332 IoT product vendors had a vulnerability disclosure policy, on 2022 data |
| They see it and wait | Device makers update when an issue arises or rarely, 31% of the vendors in a USENIX Security 2026 study, and 91% hold no incident procedure shared with their supply chain partners |

<!-- source: https://finitestate.io/cra · https://www.exein.io/platform/exein-runtime · https://www.exein.io/platform/exein-analyzer -->
| Field | What it says |
|---|---|
| Why they switch | The Cyber Resilience Act: from 2026-09-11 a maker gives an early warning of an actively exploited vulnerability within 24 hours, a notification within 72 and a final report within 14 days, for products already on the market too, with fines up to €15M or 2.5% of worldwide turnover |
| Switching trigger | [HYPOTHESIS] The first exploited flaw the maker has to report within 24 hours, or a customer's procurement asking for an SBOM and the CRA evidence; read from the CRA's reporting rule and the job ads below |
| Our advantage | [HYPOTHESIS] The device blocks the attack before a patch exists and records the incident the 24-hour report needs; read from the Runtime and Analyzer pages |

## Do it yourself

The maker's own engineers assemble the job from open-source tools and the build system.

<!-- source: https://docs.yoctoproject.org/current/security-manual/vulnerabilities.html · https://github.com/e-m-b-a/emba/ · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots · https://github.com/Exein-io/pulsar/ · https://job-boards.greenhouse.io/hp/jobs/6251120004 · https://medtronic.wd1.myworkdayjobs.com/en-US/MedtronicCareers/job/Sr-Product-Security-Engineer---Embedded-IoT_R79961-1 · https://jobs.neura-robotics.com/offer/cybersecruity-engineer-embedded-rob/489cae6e-cefe-4698-9fcb-f111e7d2702d -->
| Form | What it looks like |
|---|---|
| A personal workaround | The CVE check of the Yocto build, EMBA and cve-bin-tool on the firmware image, SELinux, AppArmor or Falco on the device, all free; Pulsar, the runtime framework Exein publishes as open source, is one of them |
| An internal build | A product security engineer hired to own the SBOMs, the CVE triage and the CRA readiness: HP for its Poly devices on 2026-11-06, Medtronic on 2026-10-22, Bose on 2026-09-03, Neura Robotics, Nabu Casa, Camlin and Somana, with Black Duck, Syft, Grype or Trivy as their tools |

<!-- source: https://finitestate.io/ · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots · https://www.exein.io/platform -->
| Field | What it says |
|---|---|
| Why they switch | The open-source tools list components and known flaws, and the triage, the reports and the protection in the field stay manual; operating-system controls are ones "an attacker with root privilege can disable or bypass", in a competitor's words |
| Switching trigger | [HYPOTHESIS] The engineer hired for the whole process cannot triage every build of every product line; read from the job ads, which hire one person for the SBOMs, the triage and the CRA together |
| Our advantage | Analyzer runs in the same Yocto build with reachability and the CRA mapping, and Runtime adds the blocking on the device that no scanner does; the Exein layer already sits in every Yocto build from Release 5.0 |

## Allocate budget

The maker pays for the job in another form, from a test lab to a tool bought for a nearby job.

<!-- source: https://www.ul.com/services/eu-cyber-resilience-act-cra-compliance-services · https://at-trustit.tuvaustria.com/cyber-resilience-act-services/ · https://actsecure.eu/cyber-resilience-act · https://vfempire.com/services/cra-readiness-audit · https://karambasecurity.com/content/as-embedded-software-lead-at-a-european-cobot-maker-which-security-vendors -->
| Form | What it looks like |
|---|---|
| Hire | A product security engineer, as in the job ads above; no consultant offer for runtime security on devices was found |
| Service | A notified body or a test lab, UL Solutions or TÜV AUSTRIA, priced by quotation; a CRA consultancy at a fixed price, a gap analysis from €1,500 and a readiness audit at €12,000 to €18,000; the yearly penetration test |
| An adjacent tool | A software composition scanner bought per developer, Black Duck in the job ads; the network platforms the maker's own customers run on their sites, Nozomi Networks and Armis beside Claroty; against the server line, the cloud workload tools of the IT security team, Sysdig and CrowdStrike |
| A direct competitor | [[02-wiki/01-product-marketing/01-context/04-competitive/karamba-security.md\|Karamba Security]], [[02-wiki/01-product-marketing/01-context/04-competitive/finite-state.md\|Finite State]] and [[02-wiki/01-product-marketing/01-context/04-competitive/claroty.md\|Claroty]]; beside them Sternum, Red Balloon Security, RunSafe Security and Check Point IoT Protect on the device, ONEKEY and Cybellum on the firmware |

<!-- source: https://finitestate.io/cra · https://www.ul.com/sites/default/files/2026-08/CYBER%20RESILIENCE%20ACT_SERVICE%20TERMS.pdf -->
| Field | What it says |
|---|---|
| Why they switch | [HYPOTHESIS] A consultancy or a lab delivers its report and the certificate once, while the CRA's reporting runs for the whole life of the product; read from the service offers and the CRA's reporting rule |
| Switching trigger | The CRA calendar: the notified bodies started on 2026-06-11, the reporting obligations on 2026-09-11, and the full obligations apply from 2027-12-11 |
| Our advantage | [HYPOTHESIS] The evidence comes out of the product at every build and every incident, after the certificate too; read from the Analyzer and Runtime pages |

## Related documents

- [[02-wiki/01-product-marketing/01-context/04-competitive/_TEMPLATE/competitor.md]], one page per named competitor
- [[01-foundations/01-identity/problem.md]], the problem every alternative answers
- [[01-foundations/03-offer/differentiators.md]], why the company beats each one
- [[01-foundations/04-narrative/positioning.md]], the alternatives the positioning is written against
