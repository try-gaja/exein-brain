---
status: emergent
scope: company
description: "Three subtopics per pillar, each a claim with angles"
last-reviewed: 2026-11-26
tags: [content]
related: []
---

# Subtopics

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.exein.io/blog · 05-projects/complete-your-brain/history.md -->

**A subtopic is the unit a post is assigned to, and each one sits under one of the [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]].** [HYPOTHESIS] 2.3 and 3.3 are our reading; the others are the claims Exein already makes again and again on its blog and its LinkedIn page.

The angles under each subtopic show its direction.

## P1: Devices under attack

### 1.1: The rule that reaches the device

<!-- source: https://www.exein.io/blog · https://www.linkedin.com/posts/exein_exein-partners-with-grinn-to-build-security-activity-7525475218426060800-_UeH -->
Makers of connected products now answer to a law for what their devices do in the field: the CRA's 24-hour reporting duty since 2026-09-11, RED 3.3 for radio products, the US Cyber Trust Mark. Exein sees makers treat it as paperwork for the audit, when the duty is to know what happened on the device. Once the rule is met from the product's own data, the report is a fact and not a reconstruction.

**Angles**:

- What the CRA's 24-hour early warning asks for, and which of it a maker can answer today
- RED 3.3, the rule already in force that most radio products shipped under
- Why "security by design" is a requirement about the release process, not the product sheet
- The products already on the market that the CRA's reporting duty covers too

### 1.2: The patch that cannot land in time

<!-- source: https://www.linkedin.com/posts/exein_php2shell-is-out-in-the-wild-two-unauthenticated-activity-7519297551326633986-w6Ti · https://www.linkedin.com/posts/gary-walshe-3077084_stop-bmc-auth-bypass-cve-2021-39296-with-activity-7500476251221159936-Fqxp -->
A fix exists and the fleet still runs the vulnerable code: the JVM that needs a restart, the BMC patch some vendors took 17 months to push, the device that no longer gets updates. Exein sees the window between disclosure and the patch running everywhere as the place attacks happen. Closing it means capping what an exploit can do while the patch waits.

**Angles**:

- Java4Shell: why the fix only takes effect once the JVM restarts, and what happens meanwhile
- The 17 months a BMC patch took to reach servers
- The devices that will never receive the next update, and how many a maker still supports
- PHP2Shell, contained with a dozen kernel rules while the patch rolled out

### 1.3: Attacks that move machines

<!-- source: https://www.exein.io/blog/whats-happening-with-the-fridge-hacks-across-europe · https://www.linkedin.com/posts/exein_physical-ai-makes-decisions-in-milliseconds-activity-7516399386369712128-_P9a -->
When a device acts on the world, a compromise is a physical event: freezers at 50°C, a robot that moves, a line that stops. Exein sees attacks on physical equipment become cheap as devices share standard software and AI lowers the effort to analyse them. A device that refuses a command outside its behaviour turns a mass attack into a single failure.

**Angles**:

- The night freezers in more than 100 European stores were heated to 50°C, and why the controllers obeyed
- Threat modelling Physical AI, where the attack surface is the world around the machine
- Why AI agents acting on devices need enforcement below the agent
- One refrigerator lost against a whole chain: what device-level refusal changes

## P2: Security inside the device

### 2.1: Block before it runs

<!-- source: https://www.linkedin.com/posts/exein_where-should-runtime-security-stand-exploitation-activity-7485248233456418816-4uDW · https://photon.exein.io/ -->
Runtime security that detects and alerts accepts the compromise as a phase; Exein argues the block has to come before execution, at the kernel. Its series on exploitation against post-exploitation makes that case attack by attack. The reader who accepts it stops buying dashboards for devices that need a refusal.

**Angles**:

- Exploitation or post-exploitation: where runtime security should stand
- What eBPF LSM hooks can refuse that a user-space agent only sees
- A shell, a downloader, persistence: the four moves Photon blocks after any exploit
- Why an alert at the SOC arrives after the machine has acted

### 2.2: Already in your build

<!-- source: https://www.exein.io/platform · https://www.exein.io/blog -->
Exein ships inside MediaTek's Genio BSP, as the default security layer of Yocto from Release 5.0 and as a standard feature of KontronOS, so most makers hold it before they talk to Exein. Its partnership announcements show the chain: chipmaker, board maker, device maker. The reader learns that adding security can mean switching on what is already there.

**Angles**:

- What the Exein layer in a Yocto 5.0 build does, and what switching it on takes
- From MediaTek's BSP to the maker's device: one integration, every product
- Kontron, AAEON, Grinn: why board makers make security a standard feature
- The new customer who already had Exein in the firmware

### 2.3: Evidence from the device

<!-- source: https://www.exein.io/platform/exein-analyzer · https://www.exein.io/platform/exein-runtime -->
Compliance assembled before each audit goes stale the day after; evidence that the build and the device produce stays current. Analyzer maps each release to the CRA and Runtime records each incident with its trace. The reader stops seeing compliance as a project and starts seeing it as an output of the product.

**Angles**:

- The SBOM a build writes, against the SBOM a spreadsheet keeps
- What an incident record from the device holds that a network log does not
- Reachability: why eleven findings matter in a list of four hundred
- Exein Ray, the agent that explains a finding and waits for approval

## P3: Building Exein, from Rome to Taipei

### 3.1: From a room in Rome to a unicorn

<!-- source: https://www.linkedin.com/posts/gianni-cuozzo-48a39031_my-turn-now270m-17b-valuation-exein-activity-7505602204075061248--jNA · https://www.linkedin.com/posts/giovanni-alberto-falcione-a099a2144_weve-raised-100m-in-new-funding-to-continue-activity-7407325118961446912-FIul -->
Exein started in 2018 with a founder from firmware security and grew through five rounds to a $1.7B valuation in 2026, told by its founders as years of being told no. The story is a claim about persistence on a hard technical bet that others dismissed. The reader who follows it trusts a vendor that will still be there for the life of their product line.

**Angles**:

- The 2018 decision: why firmware security, and why from Rome
- "Professional regret makers": the no's the company heard on the way
- What a $270M round pays for: the US, Asia Pacific and acquisitions
- The CFO's view of five rounds in eight years

### 3.2: Selling with the supply chain

<!-- source: https://exa.ai/library/podcast/pynj10zfm14/episode/42mbnsd9lph · https://www.linkedin.com/posts/gary-walshe-3077084_exein-insydesoftware-taipei-activity-7498400565102682112-TGLr -->
Exein reached its customers through the chipmakers and the ODMs that build their devices, from Taipei, Seoul and Tokyo, and the CEO says an Italian company is seen as neutral there. Half of its revenue comes from Asia Pacific. The reader learns how a security company enters a market through the components it already uses.

**Angles**:

- Why half of Exein's revenue comes from Asia Pacific
- Being Italian in Taipei: neutrality in a split supply chain
- Opening Exein Japan K.K., and what Japanese makers ask first
- The chipmaker meeting that comes before the device maker's

### 3.3: The engineers behind the kernel

<!-- source: https://www.linkedin.com/posts/exein_php2shell-is-out-in-the-wild-two-unauthenticated-activity-7519297551326633986-w6Ti · https://www.exein.io/blog -->
The technical write-ups are signed by Exein's engineers, by name, and the CTO credits the team that grew to more than 25 engineers. A reader who meets the engineers trusts the claims they write. Each post introduces one person and one problem they solved.

**Angles**:

- The engineer who wrote the WordPress blind spot article, and what he found
- How a dozen kernel rules contained PHP2Shell
- Building a robotics lab inside a security company
- Why the runtime is written in Rust

## Related documents

- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], the three themes and each founder's viewpoint
- [[02-wiki/02-demand-generation/01-context/04-content/formats-storytelling.md]] and [[02-wiki/02-demand-generation/01-context/04-content/formats-non-narrative.md]], the shape a post on an angle takes
- [[02-wiki/02-demand-generation/01-context/04-content/hooks.md]], the first lines of the post

<!-- CTA -->
---

## Want the angles your buyers respond to?

This brain ships three subtopics per pillar, read from what you publish. gaja reads your calls and hands back the subtopics and angles your buyers raise, each filed under its pillar. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
