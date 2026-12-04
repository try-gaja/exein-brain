---
status: emergent
scope: company
description: "One persona, who they are"
last-reviewed: 2026-11-26
tags: [persona]
related: []
---

# Head of Product Security · Profile

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://job-boards.greenhouse.io/hp/jobs/6251120004 -->

This profile is our reading of the role from public sources, until the role comes up in three of Exein's own calls.

**The head of product security answers for the security of the devices the company ships, from the SBOM of each release to the response when a flaw is exploited in the field, and is judged on vulnerabilities closed and reports filed on time.** This profile says who they are, and the approach page beside it says how we approach them.

## Persona at a glance

<!-- source: https://finitestate.io/cra · https://medtronic.wd1.myworkdayjobs.com/en-US/MedtronicCareers/job/Sr-Product-Security-Engineer---Embedded-IoT_R79961-1 · https://jobs.ashbyhq.com/nabucasa/52f69766-eba8-4d12-9a2e-7ad10c804840 -->
| Field | Value |
|---|---|
| Segment | [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|Shipping under a cyber rule]], where the CRA file is theirs; [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|Long-life fleets]], where they run the PSIRT for the installed fleet |
| Role in the purchase | [[01-foundations/02-audience/03-archetypes/champion.md\|Champion]] in both, and the owner after the signature |
| Job titles | Head of Product Security · Product Security Manager · PSIRT Lead · Cybersecurity Compliance Manager · Product Security & Compliance Engineer |
| Department | Engineering or quality, beside the firmware teams |
| Reports to | The head of R&D or the CTO |
| Team size | One person in a smaller maker, a PSIRT of a few engineers in a large one |
| Years in the job | / |
| Came from | [HYPOTHESIS] Embedded software, penetration testing or quality and certification |

## A day in their life

- **Triage of the findings of the week's builds and of the reports from researchers and customers**: which can be exploited, which wait.
- The SBOM of each release and its vulnerability status, "generating SBOMs, triaging reported vulnerabilities", in HP's words for the role.
- Calls with the ODM and the chipmaker on components they ship and the maker does not control.
- The file for the regulator and the customers' security questionnaires.

**Their peaks are a release date and a disclosed vulnerability in a component everyone uses.**

**They take risks on which findings to defer, and cover themselves with the file: every decision written down for the auditor.**

## Responsibilities

**Owns**: the product security process · the SBOMs · the vulnerability response · the regulatory and customer evidence. **Blamed for**: a flaw reported by an outsider first · a late report · a failed audit. **They answer for vulnerabilities in code the firmware teams, the ODM and the chipmaker write.**

## Tools

<!-- source: https://job-boards.greenhouse.io/hp/jobs/6251120004 · https://ats.rippling.com/camlin-careers/jobs/3d71411b-0e83-4416-b79e-9bb2cbeae970 -->
| Tool | What for, and how they feel about it |
|---|---|
| Syft, Grype, Trivy, Dependency-Track | The SBOM and the known vulnerabilities of each build, free and assembled by hand |
| Black Duck, SonarQube, CodeQL, Semgrep | Composition and source-code scanning, bought for the software teams |
| CycloneDX, SPDX | The SBOM formats the regulator and the customers ask for |
| The ticketing system | Where every finding becomes a ticket against a release |

**They choose the security tools and cannot change the build pipeline the firmware team owns.**

## Pain points

<!-- source: https://resiliencemedia.co/italys-exein-launches-ai-agent-to-tackle-security-risks-in-connected-infrastructure/ · https://www.usenix.org/system/files/usenixsecurity26-hu-huancheng.pdf · https://www.linkedin.com/posts/gary-walshe-3077084_embeddedworld-cra-cybersecurity-activity-7437518951154298880-QDz2 -->
| How they say it | What is really happening | Deeper truth |
|---|---|---|
| "A firmware scan can throw up hundreds of vulnerabilities" | Most findings cannot be reached on the device, and nobody can tell which | [HYPOTHESIS] Their triage depends on engineers they do not manage |
| "Manufacturers must now report vulnerabilities and provide SBOMs or face massive fines." | The CRA's 24-hour clock applies to products already sold | [HYPOTHESIS] They have no data from the devices in the field |
| [HYPOTHESIS] "Half the code is the chipmaker's." | 87% of device vendors answer for components they do not control | The BSP and the ODM's firmware are outside their reach |

**The mechanism.** [HYPOTHESIS] The rule makes them answer for the whole device, while the code, the build and the fleet each belong to someone else: every pain is a gap between what they sign and what they can see.

### What they do about it today

| Situation | What they do | What it costs |
|---|---|---|
| A release with a long list of findings | Triage by hand with the firmware engineers | Days per release, and a release held |
| A disclosed flaw in a common component | A spreadsheet of affected products and a patch campaign | Weeks before the patch reaches the field |
| An audit or a customer questionnaire | Assemble the evidence from tools and tickets | A consultancy's fee, a gap analysis from €1,500 |

## Jobs to be done

1. **Know which vulnerabilities in our products can actually be exploited.** "need context for prioritization", in Exein's words for the role.
2. **Show the regulator and our customers that our products are secure.** "evidence they can review and share".
3. **Hear of an attack in the field from our own devices, first.** [HYPOTHESIS] Read from the fleet functions of Exein Runtime.

## Fears and concerns

- **A researcher finds it first.** A public disclosure on a product they signed off is their name in the news.
- **The 24-hour clock runs out.** A late report under the CRA is a fine on the company and a failure on their file.
- **The firmware team says no.** A tool they cannot get into the build is a purchase they defended for nothing.
- **A component they cannot fix.** A flaw in the chipmaker's code waits for the chipmaker.

## Objectives

| Item | Value |
|---|---|
| Measured on | Vulnerabilities open per product · time to fix · reports filed on time · audits passed |
| Cares about | Products that do not hurt anyone in the field |
| Measures own success | A release that ships with nothing exploitable left |
| Winning looks like | An attack in the field blocked and reported with its trace |
| Looks bad if | A flaw disclosed by an outsider, a fine, a recall |
| What they want and do not say | [HYPOTHESIS] A seat in the product decisions before the design is frozen |

**They are measured on closing findings, and they care about the device in the field, which no metric of theirs shows.**

## Why they matter to us

- **They hold both halves of the purchase.** The findings of the build and the incidents of the fleet are theirs, Analyzer and Runtime together; the same power lets them settle for a scanner alone.
- **They write the case the decision maker signs.** Without their file, the purchase is a cost with no rule behind it.

## Disqualifying questions

| Question | Why it kills the deal |
|---|---|
| "Who builds the firmware of your products?" | An answer that names only an outside party with no access for the maker ends the fit |
| "Which markets do your products ship to next year?" | No market under a cybersecurity rule removes the deadline |
| "Do your products get firmware updates after they are sold?" | No updates means nothing to fix and nothing to protect in a release |

## Related documents

- [[02-wiki/01-product-marketing/01-context/02-personas/head-of-product-security/approach.md]], how we approach this person
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], the roles in a purchase and who holds them
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the Segment row names
- [[02-wiki/01-product-marketing/01-context/01-messaging/user-stories.md]], the stories told through this person
- [[02-wiki/01-product-marketing/01-context/01-messaging/messaging-matrix.md]], the message for each role and stage
