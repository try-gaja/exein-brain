---
status: emergent
scope: company
description: "Who fits, as criteria a list can be filtered by"
last-reviewed: 2026-11-26
tags: [foundations, audience, icp]
related: []
---

# ICP

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/industries/industrial-iot · 05-projects/complete-your-brain/history.md -->

<!-- source: https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · https://images.nuernbergmesse.de/files/ff885c02-a84a-a7a4-682c-f140e9818842.pdf -->
**Exein sells to the companies that design and ship connected devices, the OEMs and the ODMs that build for them, whose products run Linux, an RTOS or a microcontroller with firmware they can change, and are sold where a cybersecurity rule applies.** It starts with the makers that already hold the Exein component in the chipmaker's BSP or in their board's operating system: nine new customers in ten, in the CEO's words, only need to switch it on.

## Segments

<!-- source: 05-projects/complete-your-brain/history.md -->
| Segment | Band | Who signs | Sales cycle |
|---|---|---|---|
| [[01-foundations/02-audience/02-segments/01-shipping-under-a-cyber-rule.md\|A. Shipping under a cyber rule]] | Connected products sold under the CRA, the US Cyber Trust Mark or an Asian scheme | [HYPOTHESIS] The head of R&D or the CTO who owns the release | [HYPOTHESIS] An evaluation of weeks, then the integration into the next release |
| [[01-foundations/02-audience/02-segments/02-long-life-fleets.md\|B. Long-life fleets]] | Equipment installed in energy, rail, HVAC, water and medical sites for years | [HYPOTHESIS] The VP of engineering of the product line | [HYPOTHESIS] The longest: a validation against IEC 62443 and the operators' own requirements |
| [[01-foundations/02-audience/02-segments/03-physical-ai-machines.md\|C. Physical AI machines]] | Robots, drones, autonomous vehicles and edge AI computers that run a model and act | [HYPOTHESIS] The CTO | [HYPOTHESIS] Decided with the compute platform, at design time |

[HYPOTHESIS] An account belongs to the first segment whose test it passes: C when its device runs a model and acts on a machine, B when it is equipment installed in an infrastructure for years, A for every other connected product. Every segment answers to a cybersecurity rule, and only in A is the rule the reason to buy; no segment is cut by country.

## Firmographic criteria

<!-- source: https://www.exein.io/industries/healthcare · https://www.youtube.com/watch?v=ysuXXDe2HVc · https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · https://www.foundit.hk/job/partner-sales-lead-asia-pacific-taipei-exein-taiwan-39516101 · https://www.exein.io/blog/exein-lilin-cybersecurity-global-video-surveillance -->
| Criterion | Sweet spot | Acceptable range |
|---|---|---|
| Industry | Makers of industrial IoT, energy, rail, HVAC and building, medical, automotive electronics, robotics and video surveillance devices: the eight industry pages and the customers named, Daikin, DB Systemtechnik, Hitachi Energy, LILIN | Consumer electronics and telecom equipment, the other targets of the Asia Pacific partner sales role |
| Geography | Global: Asia Pacific is half of revenue, Taiwan first, then Japan, South Korea and mainland China; Europe 30% and the United States 20%, in the CEO's split | Any market where a cybersecurity rule covers the product, reached through an ODM that ships from Asia |
| Stage and funding | Established manufacturers with product lines in mass production: Daikin, Kontron with more than 3,000 customers, LILIN with more than 40 years | [HYPOTHESIS] A funded robotics or edge AI maker with a device in production |
| Their customers | Operators of critical sites: utilities, rail, hospitals, plants, governments and smart cities | Households and businesses, through the brands of consumer and building products |

## Technology criteria

<!-- source: https://www.exein.io/platform · https://www.exein.io/platform/exein-analyzer · https://www.exein.io/partners · https://grandnewswire.com/story/exein-debuts-at-computex-partnering-globally-to-advance-new-apac-cybersecurity-standards-32409 -->
| Criterion | Sweet spot | Acceptable range |
|---|---|---|
| Stack maturity | A firmware build the maker owns, on Yocto or Buildroot, in a CI/CD pipeline | Firmware delivered by an ODM on the chipmaker's BSP |
| Tools the product replaces | Open-source scanners and hardening, the Yocto CVE check, EMBA, SELinux or AppArmor, and a source-code scanner such as Black Duck | Nothing in place: patches after a flaw is reported |
| Tools the product connects to | Yocto 5.0 or later, MediaTek Genio, Zephyr, ESP-IDF, NVIDIA Jetson and Intel platforms; the product security team's SIEM and SOAR | Another Linux build system, with the agent added by hand |
| AI tools | A model running on the device, on NVIDIA Jetson, Intel Core Ultra or another edge accelerator, in segment C | No model on the device, in A and B |

## Edge cases

<!-- source: https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · 05-projects/complete-your-brain/history.md -->
| Case | How to read it |
|---|---|
| An operator, a utility, an airport, a plant | Out: the CEO sells to the makers, "Noi non vendiamo sicurezza informatica per un utility o un aeroporto"; the account is the maker of its devices |
| A chipmaker, an ODM or a board maker | A partner that ships Exein in its BSP or its operating system, MediaTek, Kontron, AAEON, SECO, OnLogic; worked as a route to the makers, never scored as a buyer |
| A very large manufacturer | In, through its ODMs: "this manufacturer is not building the entire device by themselves", so the sale reaches it after the ODM that builds for it |
| A company that runs only servers or Kubernetes | Outside the segments; Exein Runtime for servers, cloud and AI agents is sold to it as an offering |

## Related documents

- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the accounts that are out whatever else is true
- `01-foundations/02-audience/02-segments/`, one page per segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/01-identity/category.md]], the category these buyers file the company under

<!-- CTA -->
---

## Want to know which of these criteria predicted your wins?

The rows above describe the customer the team believes in, read from the outside. Your closed deals say which criteria every won deal had and which ones made no difference.

gaja reads your closed-won and closed-lost deals in your CRM, tests every row against them, and writes the result beside each criterion. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
