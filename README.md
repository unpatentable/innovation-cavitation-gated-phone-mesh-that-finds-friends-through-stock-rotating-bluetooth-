# Cavitation-Gated Phone Mesh That Finds Friends Through Stock Rotating Bluetooth Addresses

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Mesh Networks](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=mesh-networks)

---

### Why We Invented This Technology
The false assumption, held by mesh app builders, radio standards designers and many security trainers, is that a phone cannot be findable by the peers it needs without being findable by everyone. Encryption hides the message, but the radio still announces that this phone is running a mesh app. Those exposed are protesters, journalists, medics and ordinary families who turn to Bluetooth mesh apps during internet shutdowns. Known use is modest but spikes in crises: independent counts put Uganda at about 28,000-32,000 Bitchat downloads around the January 2026 election (the developer claimed 400,000+), and usage in Iran reportedly more than tripled. The potential harm is severe (identification, arrest or worse), but my search found no documented case of someone being identified by Bluetooth scanning, so this is a credible exposure and not a proven toll. The best options today are switching the radio off, which cuts people off, or using satellite terminals, which are costly, banned in some places and also emit signals. Randomised Bluetooth addresses help against long-term tracking but do not by themselves hide that a mesh app is running. It stays unsolved because the exposed users have little market power, app makers treat encryption as the finish line, and radio visibility is dismissed as physics. Physics does mean that any transmission can be detected, but it does not require the transmission to be recognisable as a mesh app or traceable to one person in a crowd. If nothing changes, people must choose between silence and exposure, and each new shutdown pushes more of them into that choice.

### The Innovation
## Abstract
Mesh apps expose their users because each phone broadcasts an app-specific beacon. This design removes the beacon. Phones that have been bonded once in person recognise each other from the ordinary rotating Bluetooth addresses their operating systems already use. To everyone else, those addresses remain random numbers. A control law taken from sonochemistry decides when a recognised friend may be contacted: weak sightings accumulate slowly, a crowd-dependent threshold must be crossed, and one short encrypted exchange follows. An exposure index modelled on diagnostic ultrasound's Mechanical Index caps contacts per hour. The result is store-and-forward relaying on unmodified phones, with no public app identifier and a stated limit on residual exposure.

## Background & Prior Work
Bitchat's own documents [reportedly concede close-range presence exposure](https://anoni.net/news/en/2026/11/bitchat-india-block/). Briar (recalled) contacts known peers without a public beacon, but is mainly for Android and polls stored addresses. SDDR (USENIX Security 2014, recalled) provides selective recognition using its own frames. Home Assistant's [Private BLE Device](https://www.home-assistant.io/integrations/private_ble_device/) resolves phones' rotating addresses with an Identity Resolving Key (IRK), for home presence only. None, to my knowledge, combines stock-address recognition with crowd-gated relaying.

**Incumbent and margin:** against Bitchat, this design should cut observable mesh activity about 200-fold when an iPhone is the advertiser, and about 26-fold between Android phones.

**Basis:** Bitchat advertises a recognisable identifier continuously (recalled), or 3,600 s/h. This design allows 6 sessions × 3 s = 18 s/h, and 3,600/18 = 200. Android adds 120 s/h of unlabelled advertising, and 3,600/138 ≈ 26.

## Competitive Landscape & Strategic Edge
Bitchat, Bridgefy and Briar compete on range, encryption and ease of joining. Commercial mesh kits generally assume that every participant should be findable by every other participant. That assumption is the blind spot: an open network lets an observer install the same app and see what members see, so rotating or encrypting a shared beacon does not solve the problem. Imitating another product's traffic is also fragile, because imitations tend to differ in small ways (Houmansadr et al., 2013, recalled). This design uses the operating system's real frames wherever they exist, and restricts recognition to people who have met. Its advantage comes from what it leaves out, and it needs no new radio, accessory or operating-system change.

## Core Concept
**The inversion.** Conventional meshes announce first and authenticate later. Here recognition comes first and is silent. Bluetooth Low Energy phones use resolvable private addresses: a 24-bit random part *prand* plus a 24-bit hash, where hash = ah(IRK, prand). Standard bonding gives each phone the other's IRK. Afterwards the Bluetooth stack recognises that friend whenever a rotated address is heard. The app never needs to read the IRK. It only sees that a bonded device is nearby. Outsiders see an address that typically changes about every 15 minutes.

**Bonding.** Two people meet privately and hold their phones within about 10 cm. A QR code carries the app's public key and a one-time 128-bit service identifier. One phone exposes that temporary service for at most 20 s. Reading its encrypted characteristic triggers LE Secure Connections pairing with numeric comparison. The phones exchange app keys and the current channel number of their data listener, then delete the service. The target is 10–15 bonds per person, with more for medics and other hubs.

**Radio roles.**
- *iPhone as advertiser:* the app adds no advertisement and relies on the connectable frames iOS already sends.
- *Android as advertiser:* many Android phones send no steady stock frames, so the app sends a connectable advertisement with no name, service identifier or manufacturer data for 10 s in every 5 min, at 250 ms intervals.
- *Initiator:* an Android phone running a foreground service, or an iPhone with the app open. A backgrounded iPhone only accepts contacts.

**Sonochemical control law.** In sonochemistry, diffuse sound does useful work only through bubbles. Bubbles start on existing nuclei, grow by rectified diffusion over many weak cycles, and collapse briefly once a threshold is passed. The Blake threshold for small nuclei is approximately P_B ≈ p₀ + 0.77σ/R₀, so smaller nuclei need stronger driving. No physical cavitation occurs in the phone. The nucleation, growth, threshold and collapse relations are used as the controller:

| Sonochemistry | Mesh variable |
|---|---|
| Nucleus size R₀ | *n*, distinct Bluetooth addresses heard in 60 s |
| Dissolved gas | *B*, bytes waiting for that friend |
| Rectified diffusion | *G*, accumulated contact evidence |
| Blake threshold | Θ, firing threshold |
| Collapse | One encrypted session of 3 s or less |

For each bonded friend, the initiator performs these steps:

1. **Nuclei check.** Count *n*. If n < K = 20, do not initiate or advertise. Cap *n* at 100 and count groups of addresses with near-identical signal histories once, to limit spoofed crowds.
2. **Growth.** At most once every 2 s, update G ← G·e^(−Δt/30 s) + clip[(RSSI + 90)/20, 0, 2], with RSSI in dBm.
3. **Threshold.** Compute Θ = 3(1 + K/n)/(1 + B/16 KB).
4. **Exposure check.** Compute OI = C/√n, where C is the number of mesh sessions in the past hour, including the proposed one. Proceed only if OI ≤ 1.
5. **Collapse.** If G ≥ Θ, wait a random 0–2 s, connect, and start link encryption with the bonded key before sending app data.
6. **Exchange.** Open the friend's authenticated L2CAP channel, swap a digest of up to 2 KB, transfer up to 64 KB of missing messages, swap updated channel numbers and disconnect.
7. **Refractory period.** Reset G to zero and block that pair for 10 min.

**Worked example.** With n = 40 and no waiting data, Θ = 4.5. A friend heard at −70 dBm adds 1 per update, so with decay the gate opens on the sixth update, after about 10 s. With 32 KB waiting, Θ = 1.5 and it opens on the second, after about 2 s. At −87 dBm and no waiting data, G levels off near 2.3 and never fires, which avoids weak, wasteful connections. OI permits six sessions an hour at n = 40 and ten at n = 100.

**The diagnostic transfer.** Ultrasound machines display a Mechanical Index, MI = p/√f, so that operators can limit bioeffects. The Observability Index has the same form and a statistical meaning. If ordinary connections near a phone follow a Poisson process with λ per device-hour, excess C has a z-score of C/√(λn). OI assumes λ = 1, which must be calibrated locally. The app displays OI continuously, and users can lower the cap. OI covers one phone's contribution. Several mesh phones in one place add together.

**Relaying.** Messages are 256-byte bundles, padded, sealed to the recipient, and labelled with a recipient tag that changes daily. They expire after 72 h or 16 hops. Strangers are reached through chains of friends. A signed bulletin class carries warnings and "any medic" requests. On an idealised random graph with 10 bonds each and a 30% daily chance of meeting each friend, effective degree is 3, and S = 1 − e^(−3S) gives a connected share of about 94%. Typical depth for 50,000 people is ln 50,000/ln 3 ≈ 10 hops. Real social clustering will reduce this.

**Failure behaviour.** Below the crowd threshold, the phone stays quiet and offers screen-to-screen QR transfer.

## Physics & Logical Feasibility
At an assumed 300 kbit/s, 64 KB takes about 1.75 s, leaving about 1.25 s of the 3 s session for connection, encryption and the digest. Range is ordinary Bluetooth range, roughly 10–30 m in crowds (estimate). No additional radio energy or non-standard waveform is required.

The security claim is deliberately limited. The design removes public app identifiers; it does not make radio contacts invisible. A sniffer can still see that two random addresses connected, and for how long. Specialised receivers may also fingerprint individual radios by hardware imperfections.

Three assumptions are critical: iPhone stock frames must be connectable in common states, bonded addresses must resolve reliably across phone models, and Android's empty advertisement must be common enough locally not to stand out.

## Implementation Readiness & Key Constraints
All required functions exist in current Bluetooth stacks, but cross-vendor behaviour must be tested before any public release.

- **Months 0–2:** test bonding, address resolution and authenticated channels on about 20 phone models. Stop or narrow platform support where resolution fails.
- **Months 2–6:** build the gate, relay store and user interface.
- **Months 6–9:** commission independent cryptographic and radio testing. The proposed release criterion is that a detector given the full design scores an ROC AUC of 0.60 or less.
- **Months 9–12:** localisation and staged release.

Estimated cost is $440,000: engineering $260,000, security audit $90,000, radio testing $50,000, and localisation and contingency $40,000. The main dependencies are iOS background limits, Android battery management, and channel numbers that change after restart. The fallback is a one-time search of up to 128 dynamic channel values.

## Utility & Purpose
The design serves people who need to communicate during a shutdown but could be harmed by being identified as mesh users: families looking for relatives, volunteer medics, journalists, community organisers and aid workers. Users bond with trusted people beforehand, then carry their phones normally. Messages move when friends pass, without anyone opening a visible discovery mode. Immediate uses include "I am safe" notices, requests for medicine, road and shelter warnings, and delayed messages between neighbourhoods. It suits messages that can wait minutes to a day or more. It should not replace shouting for help, a nearby medic or a working emergency number.

## Potential Applications & Impact
The same method could support private staff coordination in disaster shelters, patient-group messaging where app membership reveals a diagnosis, domestic-abuse support networks, and wearables that should be findable only by their owner's devices. Researchers could reuse the Observability Index to compare the exposure of different wireless apps, much as MI allows comparison of ultrasound settings.

The wider contribution is a design rule: treat being recognised as a permission granted by a relationship, not as a property broadcast to everyone. If the approach proves reliable, operating-system vendors could offer "bonded-only discovery" directly, with steady stock advertisements on Android and per-friend keys that can be revoked. That would strengthen this mesh and improve privacy for many unrelated Bluetooth products.

## Market/Adoption Feasibility (If Applicable)
There is no hardware cost, and an open-source release avoids licence fees. The largest barrier is preparation: bonding must happen in person, ideally before a shutdown, and the network is weak until people have several bonds. Distribution through clinics, unions, faith groups and family networks fits that need because these groups already meet. App-store access is uncertain; Apple [reportedly removed Bitchat from its Indian store](https://thecybersecguru.com/news/bitchat-removed-india-app-store-meity/) following a government order. Reproducible Android builds reduce that dependence, though iPhones remain exposed to it. A sensible first market is mixed Android and iPhone communities, where Android initiates and iPhones need no added advertisement.

## Risk & Counterarguments
The most serious risk is a dishonest or captured friend. A bonded phone can recognise its partner indefinitely, and deleting a bond on one phone does not erase the key from the other. Bonding must therefore be limited to trusted people, with guidance on resetting Bluetooth identity where the phone supports it. A seized phone may also list bonded devices, so neutral device names matter. An active prober may learn that some app holds an authenticated channel, but not which app from that response alone. Android's empty advertisements could stand out. Quiet areas block automatic relay, and delivery is slower than in open meshes. Some jurisdictions restrict encryption or mesh tools, and users need plain warnings about that.

## Open Questions & Future Research Directions
Field measurement should establish λ, the ordinary connection rate per device, and test whether K = 20 is adequate in streets, homes and transport hubs. Work is needed on how several mesh phones can share one local exposure budget without signalling to each other. Android's empty advertisement should be compared with local traffic and disabled where it is distinctive. Simulations using real contact patterns should replace the random-graph estimate. Other questions include limiting damage from a hostile friend, resisting spoofed crowds, reducing iPhone foreground dependence, and measuring how far radio fingerprinting undermines address rotation. Results should be published even when they show that a platform is unsuitable.

## Novelty Threshold Justification
**Medium Novelty.** The closest mechanism found is Home Assistant's [Private BLE Device](https://www.home-assistant.io/integrations/private_ble_device/), which already recognises phones by resolving rotating addresses. That element is not claimed as new. Briar and SDDR are the closest messaging and private-encounter work from recall. The proposed new combination is (1) mutual, bonded-only recognition from stock or unlabelled frames as the sole discovery step of a relay mesh; (2) a contact gate combining accumulated evidence, waiting data and crowd size through a Blake-type threshold; and (3) an exposure cap, C/√n, derived from both MI and Poisson counting. Novelty is provisional because no patent database was searched and one of the three searches failed.

## References & Prior Art Checks
**Recalled:** Bluetooth Core Specification; Briar; Lentz et al., SDDR (2014); Houmansadr et al., "The Parrot Is Dead" (2013); Blake threshold and Mechanical Index literature.

**Prior art searched** (search excerpts reviewed, not full pages):

1. "covert peer discovery bonded phones identity resolving key resolvable private address no app-specific advertisement mesh messaging undetectable Bluetooth Low Energy": returned an error and no results.
2. "Bitchat Briar Bluetooth mesh app users detectable scanner fixed service UUID advertisement internet shutdown protest privacy analysis": [anoni.net](https://anoni.net/news/en/2026/11/bitchat-india-block/), [INCYBER](https://incyber.org/en/article/bitchat-a-survival-app-to-withstand-internet-shutdowns/), [The CyberSec Guru](https://thecybersecguru.com/news/bitchat-removed-india-app-store-meity/). Bitchat's fixed identifier was not confirmed.
3. "Home Assistant Private BLE Device integration Identity Resolving Key iPhone Android presence resolvable private address": [Home Assistant](https://www.home-assistant.io/integrations/private_ble_device/), [IRK Capture](https://github.com/DerekSeaman/irk-capture), [IRKey Explorer](https://github.com/ComputerWhisperers/IRKey-Explorer).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/cavitation-gated-phone-mesh-that-finds-friends-through-stock-rotating-bluetooth-addresses)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-cavitation-gated-phone-mesh-that-finds-friends-through-stock-rotating-bluetooth-addresses)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-cavitation-gated-phone-mesh-that-finds-friends-through-stock-rotating-bluetooth-addresses)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Cavitation-Gated-Phone-Mesh-That-Finds-Friends-Through-Stock-Rotating-Bluetooth-Addresses.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Cavitation-Gated-Phone-Mesh-That-Finds-Friends-Through-Stock-Rotating-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Cavitation-Gated-Phone-Mesh-That-Finds-Friends-Through-Stock-Rotatin.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/TrBCnNg9OPOrSiJKgC9sQHZ5nRvJ-yFLgAxVFHLERkI)
- [View Implementation Guide on Arweave](https://arweave.net/QEfGGoR1IX3ssgUjAODLfwT4kmJlk9Ho2qJGpYDkR40)

**Suggested Citation:**
> Unpatentable.org (2026). *Cavitation-Gated Phone Mesh That Finds Friends Through Stock Rotating Bluetooth Addresses.* Defensive Publication Series.
> https://unpatentable.org/innovation/cavitation-gated-phone-mesh-that-finds-friends-through-stock-rotating-bluetooth-addresses

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Mesh Networks",
  "published": "2026-12-31",
  "arweave_main_tx": "TrBCnNg9OPOrSiJKgC9sQHZ5nRvJ-yFLgAxVFHLERkI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "QEfGGoR1IX3ssgUjAODLfwT4kmJlk9Ho2qJGpYDkR40",
  "value_unlocked": "$0.5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
