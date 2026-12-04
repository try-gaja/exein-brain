---
status: emergent
scope: company
description: "Who takes part in a purchase, and how they move"
last-reviewed: 2026-11-26
tags: [foundations, audience, persona]
related: []
---

# Buying committee

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · 05-projects/complete-your-brain/history.md -->

[HYPOTHESIS] Our reading of the roles from the people quoted on Exein's pages and partnership releases, the job ads of device makers, the CEO's interviews and the product.

**Six roles take part in a purchase of Exein, and the one that decides its pace is the engineering that must fit an agent into a device already designed.** The committee is largest for long-life fleets, where the maker's customers and their rules join it, and smallest for Physical AI machines, where the CTO who picks the compute platform holds most of it.

## Roles at a glance

<!-- source: https://www.exein.io/ · https://www.exein.io/blog/introducing-exein-ray-the-ai-agent-that-makes-firmware-security-easier · https://job-boards.eu.greenhouse.io/exeinspa/jobs/4989641101 · https://www.exein.io/partners -->
| Role | What they do | Shipping under a cyber rule | Long-life fleets | Physical AI machines |
|---|---|---|---|---|
| Decision maker | signs | The head of R&D or the CTO who owns the release | The VP of engineering of the product line | The CTO |
| Champion | carries the deal inside, cannot sign | The product security or cybersecurity compliance manager | The head of product security or the PSIRT lead | The embedded or robotics software lead |
| Influencer | gives an opinion, has no veto | The ODM or board maker that ships the Exein component, the chipmaker's field engineer, a CRA consultancy | The same, and the operators who name device-level security in their tenders | The edge AI platform maker, AAEON, OnLogic or ASRock Industrial |
| Gatekeeper | says no on the money, cannot say yes | Procurement, on a cost added to every release | Product line finance, on a per-device cost in the bill of materials | The CEO or the CFO, on a cost per machine |
| Technical gate | says no on risk and fit, cannot say yes | The firmware and BSP team, on the build and the footprint | The firmware team and the certification owner, on memory and the type test | The robotics software team, on CPU and latency |
| End user | uses the product every day after the signature | Firmware engineers in Analyzer, the compliance team in its reports | The product security team in the Runtime console or its SIEM | The robotics software team and its security architect |

The Champion, the Decision maker and the End user have a page of their own: [[01-foundations/02-audience/03-archetypes/champion.md]], [[01-foundations/02-audience/03-archetypes/decision-maker.md]], [[01-foundations/02-audience/03-archetypes/end-user.md]]. The sections below describe the Gatekeeper, the Technical gate and the Influencer.

## Gatekeeper

| | Shipping under a cyber rule | Long-life fleets | Physical AI machines |
|---|---|---|---|
| Who holds it | Procurement of the device maker | Finance of the product line | The CEO or the CFO |
| What it can block | A yearly subscription added to the product's cost, Analyzer listed at $50,000 a year | A licence per device on a fleet of thousands | A cost on every machine shipped |
| What it fears | Paying a tool while also paying the consultancy and the notified body | A per-device cost that erodes the margin of a product priced years ago | Cost per unit before the volume arrives |
| What it needs to say yes | The fine it avoids, up to €15M or 2.5% of worldwide turnover, against the price | Security sold on to the operator as a paid feature, the "new revenue stream for OEMs" | A price that scales with the machines shipped |
| How it stops the deal | Asks to wait for the consultancy's gap analysis | Moves the licence to the next hardware generation | Asks for a free period until volume |

## Technical gate

<!-- source: https://www.ithome.com.tw/news/175206 · https://www.linkedin.com/posts/gary-walshe-3077084_exein-asrockindustrial-taipei-activity-7498025196495269889-o7Go · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance -->
| | Shipping under a cyber rule | Long-life fleets | Physical AI machines |
|---|---|---|---|
| Who holds it | The firmware and BSP team | The firmware team and the owner of the certification | The robotics software team |
| What it can block | A change to the build pipeline | An agent on a certified device with little memory | An agent in the real-time path |
| What it fears | A new tool that breaks the release | A footprint that does not fit, as on ASPEED's BMC chip, where Exein cut it by about 70% | Latency and CPU taken from motion and inference |
| What it needs to say yes | Analyzer running in Yocto or Buildroot with no agent | A validation on its own hardware: "weeks of intensive testing and technical validation" | The overhead measured on its platform, 1% CPU in Exein's words |
| How it stops the deal | Reports false positives from the scan | Fails the validation on one device family | Benchmarks the agent under load and reports a regression |

## Influencer

<!-- source: https://www.exein.io/partners · https://www.exein.io/blog/exein-kontron-partnership-runtime-security · https://www.foundit.hk/job/partner-sales-lead-asia-pacific-taipei-exein-taiwan-39516101 -->
| | Shipping under a cyber rule | Long-life fleets | Physical AI machines |
|---|---|---|---|
| Who holds it | The ODM or board maker, the chipmaker's field engineer, a CRA consultancy | The ODM, the connectivity operator, the operators that buy the equipment | The edge AI platform maker |
| What it can block | A recommendation for another tool | A tender written around network security only | A platform without Exein validated |
| What it fears | A component it supports that fails at the customer | A device that fails in a customer's site under its name | A platform that loses a robotics design win |
| What it needs to say yes | Exein already in its BSP or operating system | Exein standard in its OS, as KontronOS makes it | Exein validated on its boards |
| How it stops the deal | Stays silent when asked | Writes the requirement for a different layer | Recommends the security its own stack ships |

## One person, two roles

<!-- source: https://www.exein.io/blog/exein-and-grinn-partner-to-build-security-into-edge-ai-devices-from-the-start -->
| Who | The two roles | What it changes |
|---|---|---|
| The CTO of a small robotics or device maker | Decision maker and technical gate | Two conversations with one person: the fit on the device first, then the price |

## Owner after the signature

<!-- source: https://job-boards.eu.greenhouse.io/exeinspa/jobs/4989641101 -->
| Segment | Who holds it | The role they already hold | Typical job title |
|---|---|---|---|
| Shipping under a cyber rule | The product security team | The release's security and compliance | Product Security Manager, Cybersecurity Compliance Manager |
| Long-life fleets | The PSIRT or product security team | The response to vulnerabilities in shipped products | PSIRT Lead, Head of Product Security |
| Physical AI machines | The security architect of the robotics software team | The architecture of the machine's software | Security Architect, Embedded Software Lead |

## Committee dynamics

<!-- source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://blog.headline.com/p/securing-physical-ai-our-investment -->
| Pair | What happens | What we do |
|---|---|---|
| ODM and maker | The ODM is tasked by the maker with security, "and everything looks great until somebody has to sign something" | Bring the maker's signer in while the ODM validates |
| Champion and technical gate | The product security manager wants the tool and the firmware team fears a change to the build | Start with Analyzer, which needs no agent, then Runtime |
| Gatekeeper and the rule | Procurement weighs a subscription against a one-off consultancy | Put the 24-hour reporting duty, which runs for the life of the product, beside the price |
| Chipmaker and maker | Nine new customers in ten already hold the Exein component in their software | Open on activation of what they hold, never on a new install |

## Related documents

- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
- [[01-foundations/02-audience/03-archetypes/end-user.md]], who uses the product after the signature
- [[01-foundations/02-audience/01-icp/icp.md]], the segments the columns follow
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], the questions that find each role on a call

<!-- CTA -->
---

## Want the committee read from your own deals?

This committee is read from the outside. Your recordings and your CRM show who joined the calls, who raised the objection and who stopped answering before the signature.

gaja reads them and names the role each person played in the deals you won and lost, so this page describes the people who decide your deals. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
