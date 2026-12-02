---
status: emergent
scope: company
description: "How each signal is said in an email or a DM"
last-reviewed: 2026-11-26
tags: [gtm, signals]
related: []
---

# Signal to outreach

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md -->

**Signal to outreach is how a signal is spoken about in an email or a DM: for each kind of signal on a device maker, the wedge it opens, the pain behind it and the angles that say it.**

An angle states what usually happens on a team like theirs, and the signal stays inside the sentence. No line here is sent as written: an angle goes into a template of [[02-wiki/02-demand-generation/01-context/03-outbound/email-frameworks.md]] or [[02-wiki/02-demand-generation/01-context/03-outbound/dm-frameworks.md]], and the template is adapted to the account. The signals are those of [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], and the wedges those of [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]. The signal picks the wedge. Where the account shows no signal, or only signals nobody has verified, the wedge is the one whose For whom field names the persona we are writing to.

## Job descriptions

### A product security or CRA role opened

- **Signals**: A Product Security Engineer, PSIRT Lead or Cybersecurity Compliance Engineer role open · SBOM tools named in a job ad
- **Wedge**: Your firmware, scanned
- **Pain**: The maker has just made one person answerable for the security of every product it ships, and that person inherits a release calendar and a scan nobody has triaged.
- **Angles**
  - "When a maker hires its first PSIRT lead, the first month usually goes into finding out which of the open findings can be reached at all."
  - "A new product security role tends to inherit the CRA file before it inherits a tool to write it."
  - "Teams that post an SBOM role around the CRA's reporting date are often building by hand what their build could produce."

### A firmware team on Yocto or embedded Linux

- **Signals**: A firmware role that names Yocto, Buildroot, embedded Linux or Zephyr · The account's Yocto layers on GitHub
- **Wedge**: Your firmware, scanned
- **Pain**: The team owns a build pipeline it protects from change, while security asks it for scanners and agents.
- **Angles**
  - "Firmware teams on Yocto usually refuse a new tool in the weeks before a release, and security waits for the next one."
  - "On Yocto 5.0 the security layer is often already in the build, switched off."
  - "Embedded teams tend to see security as tickets added to their sprint, not as part of the build."

## Public sources

### No disclosure policy, a product on the EU market

- **Signals**: No vulnerability disclosure policy and no security.txt on the site · A first product announced for the EU market, or a radio product under RED 3.3
- **Wedge**: The CRA 24-hour kit
- **Pain**: The maker sells into the EU with no published way to receive a vulnerability report, while the CRA asks it to report an exploited one within 24 hours.
- **Angles**
  - "Makers with no disclosure policy usually learn of their first exploited flaw from a customer, and the 24 hours start then."
  - "The CRA's first report tends to be written the day it is due, from whatever the team can find."
  - "A product new to the EU often carries a compliance file built for the CE mark, before the CRA."

### An attack on devices like theirs

- **Signals**: Devices of the account's category attacked · An executive posting on the CRA, device security or a recent attack
- **Wedge**: Your board, attacked
- **Pain**: The news showed devices like theirs running commands from anyone, and the maker cannot tell whether its own would refuse them.
- **Angles**
  - "After the freezer controllers in November, makers of connected equipment have mostly been asking one question: would ours have obeyed?"
  - "Network advice after an attack like that usually stops at taking interfaces off the internet, which leaves the devices that no longer get updates."
  - "A maker's first answer to its customers after such an attack is often a firewall checklist, because the device itself has nothing to show."

### An edge AI platform in the datasheet

- **Signals**: NVIDIA Jetson, Intel Core Ultra or an edge AI board named in the product's datasheet · A funding round for a robotics, drone or edge AI maker
- **Wedge**: Your board, attacked
- **Pain**: The maker is choosing the compute platform of its next machine, and security is the part of the stack that gets decided after the design is frozen.
- **Angles**
  - "Robotics teams usually pick the compute platform first and discover the security question at the first customer review."
  - "On a stock Ubuntu image the hardening is often something a root user can switch off, and a customer's IT team tends to ask exactly that."
  - "After a round, machine makers tend to ship faster than they harden."

## Company events

### A new product line or generation

- **Signals**: A new connected product line launched · The end of a hardware generation announced
- **Wedge**: Your firmware, scanned
- **Pain**: A new generation is the one moment the maker can add security to the firmware without retrofitting it.
- **Angles**
  - "A new product generation is usually the cheapest moment to put security in the firmware, and the one most often missed."
  - "Makers that retrofit security after launch tend to pay for it once per device family."
  - "The last firmware of a generation often ships without the protections the next one plans."

### A tender that asks for device security

- **Signals**: An operator's tender that asks for device-level security or IEC 62443-4-2 · A security advisory or a recall on the account's installed equipment
- **Wedge**: Your board, attacked
- **Pain**: The operator now asks the maker to prove what its devices do when attacked, and the maker's answer sits with the operator's network.
- **Angles**
  - "When an operator writes device-level security into a tender, the maker usually has the network answer and not the device one."
  - "Equipment makers with a recall behind them tend to be asked for evidence from the device on the next tender."
  - "Operators' IEC 62443 questions often reach the firmware team weeks before the bid closes."

## Our own surfaces

### A scan requested, a guide downloaded

- **Signals**: A request for the free scan · A download of the CRA guide · A visit to the Exein booth at a fair
- **Wedge**: Your firmware, scanned
- **Pain**: Someone at the maker has started measuring its exposure and needs the result on their own product.
- **Angles**
  - "A CRA guide is usually downloaded to answer one question about one product."
  - "A booth visit at Embedded World usually ends with a question about one device, which a scan answers."
  - "Teams that take the guide often stop at the classification, before the reporting duty."

### A scan delivered and not followed

- **Signals**: A free scan delivered with no meeting after it · A partner's introduction that stopped moving
- **Wedge**: Your board, attacked
- **Pain**: The maker has seen its findings and has not decided who fixes them or how the devices in the field are covered.
- **Angles**
  - "After a scan, the findings usually wait for a release slot, and the devices already shipped wait longer."
  - "A scan tells a team what is in the build; the question that usually stalls is what happens on the devices already out."
  - "Teams that saw their reachable findings often ask next what their device does if one is used before the fix."

## Related documents

- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the signals each section groups
- [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]], the wedges each section opens, and the persona each one fits
- [[01-foundations/01-identity/problem.md]], the pain the signals point to
- [[02-wiki/02-demand-generation/01-context/03-outbound/outreach-guidelines.md]], the rules every angle is written against
- [[02-wiki/02-demand-generation/01-context/03-outbound/email-frameworks.md]] and [[02-wiki/02-demand-generation/01-context/03-outbound/dm-frameworks.md]], the templates an angle goes into

<!-- CTA -->
---

## Want the angles rewritten from what got answered?

The angles above are our reading of your market. The ones worth keeping come out of your own sends: which angle got a reply, on which signal, from which persona.

gaja runs the audit of your sequencer or your Gmail: which emails got a reply, what they have in common, and the angles of this page rewritten from them. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
