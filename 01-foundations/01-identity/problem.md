---
status: emergent
scope: company
description: "The problem the company solves, in the buyer's words"
last-reviewed: 2026-11-26
tags: [foundations, identity]
related: []
---

# The problem we solve

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/platform · 05-projects/complete-your-brain/history.md -->

## The problem

"Our devices now act on machines in the physical world, their firmware ships with flaws we find too late, and an attack reaches them in hours while our fix still has to reach every device in the field." Our reading, in the device maker's voice, of the way the company puts it: "As AI collapsed vulnerability discovery and exploitation from months to hours, human-speed detection-then-response can't keep up", and, on the funding post of 2026-09-16, "A compromised machine doesn't leak data, it takes an action in the real world."

## Who feels it

<!-- source: https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier -->
| Who | What it looks like |
|---|---|
| The firmware engineer | Gets a scan of the build with a long list of vulnerabilities and cannot tell which ones can be reached on this device and which hold the release; the company says engineers "need to understand what a finding means for a build" |
| The product security team | Answers for the devices once they ship and has to decide which flaw to patch first across the fleet; it needs "context for prioritization" |
| The compliance team | Must show regulators the components, the vulnerability handling and, from September 2026, reports of exploited flaws, with the facts held in engineering tools; it needs "evidence they can review and share" |

## Why it matters now

<!-- source: https://www.exein.io/blog/exein-and-grinn-partner-to-build-security-into-edge-ai-devices-from-the-start · https://cra.exein.io/ · https://www.exein.io/about -->
Under the EU Cyber Resilience Act the reporting of exploited vulnerabilities and incidents applies from September 2026 and the security-by-design requirements follow, with fines between €5M and €15M, or 1% to 2.5% of global turnover, for a maker that fails them. The devices changed in the same years: they run models and drive machines, so a compromised one causes "physical harm", in Gianni Cuozzo's words, where a compromised laptop loses data.

## The problem families

<!-- source: https://www.exein.io/platform · https://www.exein.io/ -->
| Family | The problem in one line | What in the company answers it |
|---|---|---|
| Attacks in the field | A shipped device runs whatever command reaches it, and its maker learns of the attack after it ran | Exein Runtime, on the device |
| Flaws in the firmware | The firmware ships with vulnerabilities found after release, and nobody knows which can be exploited | Exein Analyzer, in the build |
| Compliance | The CRA and the US Cyber Trust Mark ask for evidence the engineering tools do not produce | Analyzer's CRA evidence mapping and Runtime's incident reports |

### Attacks in the field problems

<!-- source: https://photon.exein.io/ · https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai -->
| Problem | What it looks like |
|---|---|
| Attacks arrive faster than patches | About 5,000 new attacks a week across the devices Exein protects, five times the year before |
| The alert comes after the damage | "An attack happens, an alert is fired and a team reacts. This model accepts compromise as a phase" |
| The fleet is not watched | [HYPOTHESIS] The maker holds no record of what runs on a device in the field and hears of an attack from its customer, read from the Runtime page's "Fleet-wide threat intelligence" |

### Flaws in the firmware problems

<!-- source: https://www.exein.io/about · https://www.exein.io/platform/exein-analyzer -->
| Problem | What it looks like |
|---|---|
| Vulnerable firmware is the norm | "over 90% of firmware was vulnerable" when the company was founded |
| The scanner sees the code, not what ships | "Binary analysis catches what source code scanning misses" |
| Too many findings to act on | [HYPOTHESIS] Engineers triage by hand a list in which most findings cannot be reached, read from the reachability scoring and LLM filtering Analyzer leads with |

### Compliance problems

<!-- source: https://cra.exein.io/ · https://www.exein.io/ -->
| Problem | What it looks like |
|---|---|
| The rule applies to every product with software | "The CRA applies to any company that manufactures or develops products with digital elements" |
| Several standards at once | ETSI EN 303 645, IEC 62443, the CRA, the Radio Equipment Directive 3.3 and the US Cyber Trust Mark, listed on the home page |

## Related documents

- [[01-foundations/01-identity/identity.md]], what the company is
- [[01-foundations/02-audience/01-icp/icp.md]], who has the problem, as criteria a list can be filtered by
- [[01-foundations/03-offer/offerings.md]], what the company does about it
- [[01-foundations/04-narrative/messaging.md]], what the problem costs
