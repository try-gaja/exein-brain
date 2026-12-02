---
status: emergent
scope: company
description: "One segment: who they are, their pains, how they buy"
last-reviewed: 2026-11-26
tags: [foundations, audience, icp]
related: []
---

# Segment A: Shipping under a cyber rule (connected products sold under a cybersecurity law)

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/blog/exein-and-grinn-partner-to-build-security-into-edge-ai-devices-from-the-start · 05-projects/complete-your-brain/history.md -->

<!-- source: https://finitestate.io/cra · https://exa.ai/library/podcast/g864bxcx4tf/episode/tnzdh7rr8yh -->
**Shipping under a cyber rule: makers of connected products sold where a cybersecurity law now applies, the EU's Cyber Resilience Act first, then the US Cyber Trust Mark and the schemes of Japan, South Korea and Taiwan.** Since 2026-09-11 a maker selling in the EU gives an early warning of an exploited vulnerability within 24 hours, and the full requirements apply from 2027-12-11. Every release now ships with an SBOM, a vulnerability process and the evidence a regulator or a buyer's procurement asks for.

## Segment at a glance

<!-- source: https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance · 02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md -->
| Item | Value |
|---|---|
| Revenue | / |
| Employees | / |
| Funding | [HYPOTHESIS] Established manufacturers, private or listed: the approach goes through the compliance deadline, never through a funding round |
| Team it serves | The product security or compliance team, and the firmware engineers who build each release |
| Typical stack | Yocto or Buildroot in a CI/CD pipeline, the chipmaker's BSP, open-source SBOM and CVE tools, a source-code scanner such as Black Duck |

## Pain points

<!-- source: https://www.linkedin.com/posts/gary-walshe-3077084_embeddedworld-cra-cybersecurity-activity-7437518951154298880-QDz2 · https://resiliencemedia.co/italys-exein-launches-ai-agent-to-tackle-security-risks-in-connected-infrastructure/ · https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://www.onlogic.com/blog/future-proof-your-edge/ · https://www.usenix.org/system/files/usenixsecurity26-hu-huancheng.pdf -->
| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| The reporting clock | "Manufacturers must now report vulnerabilities and provide SBOMs or face massive fines.", Exein's CCO at Embedded World 2026 | Fines up to €15M or 2.5% of worldwide turnover under the CRA | [HYPOTHESIS] Nobody owns the 24-hour report: the facts sit in the build and in the field, with two different teams |
| Findings nobody can triage | "A firmware scan can throw up hundreds of vulnerabilities, leaving engineers to work out which an attacker could actually exploit." | A release held while engineers triage by hand | [HYPOTHESIS] The team cannot tell which flaws can be reached on its own device |
| Security as friction | "embedded security was never loved by OEMs and ODMs is because it was complex and it creates a lot of friction", the CEO | Certification timelines of months, which Exein's compliance tool brings to weeks in its CTO's words | Security bought after the design, when it costs most |
| Components they do not control | [HYPOTHESIS] "We answer for code we never wrote." | 87% of device vendors are held responsible for security that depends on components they do not control, in a USENIX Security 2026 study | The chipmaker's BSP and the ODM's firmware carry most of the code |

## Goals

| Goal | How they measure it |
|---|---|
| Ship every release compliant | [HYPOTHESIS] Releases shipped with their SBOM and CRA evidence, against releases held |
| Report on time | [HYPOTHESIS] Exploited vulnerabilities reported within the 24 hours |
| Pass the customer's procurement | [HYPOTHESIS] Security questionnaires and certifications passed without a delay to the deal |

## Value proposition

**Ship every release with its SBOM, its exploitable flaws fixed and its CRA evidence written, and report an attack from the field inside the 24 hours.** It leads here because the rule is the deadline this segment must meet; in the other two segments the rule comes after the fleet and the machine.

## Current alternatives

<!-- source: 02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md -->
| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | Patches after a flaw is reported; only 27% of 332 IoT vendors had a disclosure policy | The 24-hour clock applies to products already on the market |
| Do it yourself | A product security engineer with the Yocto CVE check, EMBA, Syft and Grype, as HP, Medtronic and Bose hire for | Analyzer in the same Yocto build, with reachability and the CRA mapping written for the engineer |
| Allocate budget | A CRA consultancy, a gap analysis from €1,500 or an audit at €12,000 to €18,000, a notified body, or Finite State | Evidence the product produces at every build and every incident, after the certificate too |

## Barriers

<!-- source: https://www.exein.io/blog/exein-and-grinn-partner-to-build-security-into-edge-ai-devices-from-the-start · https://www.usenix.org/system/files/usenixsecurity26-hu-huancheng.pdf · https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier -->
- **Security came after the design.** "For device makers, building protection in at the design stage is far simpler, and far cheaper, than retrofitting it", and most products on sale were designed before the rule.
- **The code is not theirs.** The chipmaker's BSP and the ODM's firmware carry components the maker cannot change on its own.
- **Two teams hold half each.** [HYPOTHESIS] Firmware engineering owns the build and compliance owns the file, and neither owns the tool, read from the three roles the Ray article names.

## Buying process

<!-- source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://aws.amazon.com/marketplace/pp/prodview-5vdqq3bwbog4c -->
| Item | Value |
|---|---|
| Who signs | [HYPOTHESIS] The head of R&D or the CTO, on the case the product security or compliance manager builds |
| Budget | [HYPOTHESIS] A compliance line approved with the product's release plan; Analyzer is listed at $50,000 a year |
| Sales cycle | [HYPOTHESIS] Weeks of evaluation on one product's firmware, then the rollout release by release |
| Way in | The compliance deadline, through the product security or compliance manager; through the ODM or board maker that already ships the Exein component, since nine new customers in ten already hold it |
| Owner after the signature | The product security team, with the firmware engineers acting on Analyzer's findings |

## Channels

<!-- source: https://www.exein.io/platform · https://www.exein.io/partners · https://www.linkedin.com/posts/exein_exein-upcoming-events-activity-7518213988317483009-U3kW -->
- **The chipmaker's BSP and the Yocto layer.** Exein ships inside MediaTek Genio and every Yocto build from Release 5.0, so the account often holds it before the first call.
- **The ODMs and board makers.** Kontron, AAEON, SECO, OnLogic and Grinn offer Exein as a standard feature to the makers they build for.
- **The fairs of embedded and compliance.** Embedded World, electronica, it-sa, Japan IT Week and COMPUTEX, where Exein shows the CRA tooling.
- **Distributors and consultancies.** Marubun in Japan and the cybersecurity consultancies of the partners page.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
