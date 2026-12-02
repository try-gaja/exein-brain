---
status: emergent
scope: company
description: "The assets that set the company apart, and its moat"
last-reviewed: 2026-11-26
tags: [foundations, offer]
related: []
---

# Differentiators

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/platform · 05-projects/complete-your-brain/history.md -->

[HYPOTHESIS] Our reading of Exein's site, the CEO's interviews and the investor's note, against the pages of Karamba Security, Finite State and Claroty.

**In front: Exein is security for Physical AI, it already ships inside the chipmakers' BSPs and the Yocto build, one runtime runs from a microcontroller to a server, and it reads the attacks on two billion devices.**

## Assets at a glance

| Group | Assets | When it is used |
|---|---|---|
| In front | Physical AI security · inside the supply chain · one runtime from microcontroller to server · two billion devices of attack data | in the pitch, what the company leads with |
| Demo proof | the scan of the buyer's own firmware · an attack refused at the kernel · the footprint on a constrained chip · the incident explained | in the demo, to show the product working |
| Strategic line | distribution by default · telemetry for a foundation model | with a CFO and with investors |
| Background | a founder from firmware security · Rome and Taipei | in conversation, when the topic comes up |

## Assets in front

<!-- source: https://www.exein.io/ · https://karambasecurity.com/content/how-does-exein-compare-with-other-runtime-protection-options-for-ros-2-robots · https://www.buzzsprout.com/2359737/episodes/20138753-your-car-phone-smart-home-are-all-potential-targets-ai-cybersecurity-expert-gianni-cuozzo · https://images.nuernbergmesse.de/files/ff885c02-a84a-a7a4-682c-f140e9818842.pdf · https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai -->
| Asset | Description | Value for the customer |
|---|---|---|
| Physical AI security* | The line the home page leads with, "Next-generation Physical AI cybersecurity": protection for devices that run a model and act, where "the consequence isn't data loss, it's physical harm" | A machine that refuses an action outside its policy before it moves |
| Inside the supply chain | Exein ships in MediaTek's Genio BSP, as the default security layer of every Yocto build from Release 5.0, and as a standard feature of KontronOS; nine new customers in ten already hold the component, in the CEO's words. None of the three competitors ships inside a chipmaker's BSP | Security switched on in software the maker already builds with, no new integration |
| One runtime, microcontroller to server | Agents for ESP-IDF, Zephyr and FreeRTOS, Linux back to kernel 2.6.37, Photon on Linux 6.12 and later, and the same platform on servers, containers and AI agents; Karamba states 500KB agents on embedded Linux, Finite State runs nothing on the device, Claroty watches the network | One vendor and one console across every device family of a product line. The Zephyr agent detects only, for now |
| Two billion devices of attack data | About 5,000 new attacks a week across "our network of two billion devices", five times the year before | Detection trained on attacks seen on devices like theirs |

\* Karamba Security writes for the same robot, cobot and drone makers on five pages of 2026-11-12, which name Exein as the head-on comparison.

## Demo proof

<!-- source: https://content.exein.io/scan · https://www.exein.io/blog/whats-happening-with-the-fridge-hacks-across-europe · https://www.ithome.com.tw/news/175206 · https://www.exein.io/platform/exein-runtime -->
| Asset | Description | Value for the customer |
|---|---|---|
| The scan of their own firmware | Analyzer on the image of the buyer's device: the components, the hidden risks such as "buffer overflows, unsafe dependencies, and outdated third-party libraries", and "a clear compliance snapshot" | The findings that matter on their device, seen before the purchase |
| A command refused at the kernel | Photon enforcing policy in the kernel: the freezer command to go to 50°C refused because it falls outside the device's normal behaviour | The attack of November 2026 on European supermarkets, stopped on the device |
| The footprint on a constrained chip | On ASPEED's BMC chip Exein cut its footprint by about 70% to fit the ROM; the Runtime page states 1% overhead against "5X Higher" for other runtimes, with no benchmark named | An agent that fits the device they already ship |
| The incident explained | Forensic reconstruction of each incident, its cause written by Exein's language models, sent to the console or their SIEM | The evidence for the regulator's report, ready when the clock starts |

## Strategic line

<!-- weight: 0.55 | source: https://blog.headline.com/p/securing-physical-ai-our-investment · https://www.exein.io/blog/exein-raises-270m-at-1-7bn-valuation-to-build-the-security-layer-for-physical-ai -->
| Asset | Description | Value for the customer |
|---|---|---|
| Distribution by default | "some partners are moving from opt-in to opt-out, proactively embedding Exein in every new device they ship", and integration decisions "last for entire production cycles" | A security layer that stays for the life of the product line |
| Telemetry for a foundation model | A proprietary foundation model for Physical AI security, its first models expected in the first quarter of 2027, trained on the attacks the installed base sees | Detection that improves with every device protected |

## Background

<!-- source: https://partechpartners.com/companies/exein · https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph -->
| Asset | Description | Value for the customer |
|---|---|---|
| A founder from firmware security | Gianni Cuozzo built the firmware security consultancy Aspisec and was rapporteur on firmware security policy at the UN Economic Commission for Europe | A vendor that knows how devices are attacked |
| Rome and Taipei | An Italian company with its Asia Pacific headquarters in Taipei, beside the ODMs: "essere italiani in Asia Pacifico significa non essere percepiti schierati al 100% da una parte del mondo" | A supplier that works with makers on both sides of the US and China supply chains |

## The moat

**Exein sits inside the chipmakers' BSPs and the default Yocto build, and every device that ships with it adds to the attack data of two billion devices: an agent can be copied in a year, the place in the supply chain and the data cannot.**

- **What the moat is not**: kernel enforcement on eBPF, which Karamba sells and open-source tools such as Falco and Tetragon offer
- **The test**: if Exein's engine were swapped, the maker would keep a security layer already in its BSP and the incident history of its fleet

## Related documents

- [[01-foundations/03-offer/offerings.md]], what the assets are built into
- [[01-foundations/04-narrative/positioning.md]], how the assets in front become the position
- [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]], what each asset is compared against
