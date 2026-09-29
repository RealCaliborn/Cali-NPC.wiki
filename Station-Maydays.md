[Home](Home)

# Station Maydays

Some PRTH and ECHO stations broadcast a mayday during a hostile assault. Answering means travelling to the station and defeating every attack wave for a payout. A defended station can be assaulted by several factions, with Easy, Medium, and Hard variants.

For where the ships in these waves sit on the firepower ladder, see [Danger Scale](Danger-Scale). For the broader set of reinforcement mechanics the waves lean on, see [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters). For the base encounter types, see [Encounters](Encounters).

## How an assault is chosen

- **Defended stations:** PRTH and ECHO both field station variants that can send a mayday.
- **Who attacks whom:**
  - **PRTH-defended stations** can be assaulted by **VOID, ECHO, GIRR, or BASS**.
  - **ECHO-defended stations** can be assaulted by **VOID, PRTH, GIRR, or BASS**.
  - GKNT never assaults a station (see [GKNT below](#a-note-on-gknt)).
- **Any difficulty can appear, whatever your strength.** As of 3.6.0 the mayday threat gate was removed (`UseThreatLevelCheck:false`), so your combat strength no longer decides which tier you see — Easy, Medium, and Hard are all eligible from the very start of a run. The three tiers differ only in how many waves they run and how large the attacking formations are:

| Difficulty | Waves |
|---|---:|
| Easy | 3 |
| Medium | 5 |
| Hard | 5 |

This means even a lightly-armed or brand-new player can be pulled into a Hard, five-wave capital battle — the scripted maydays are no longer something you have to grow into. MES picks the specific station, difficulty, and attacking faction using normal encounter selection and relative frequency weights (the tiers share the same weight). *(Before 3.6.0 these were threat-gated: Easy needed 1,000 combat score nearby, Medium 2,000, Hard 5,000.)*

- **How the station itself arrives.** Mayday stations are **space random encounters**: they appear only as you travel through open space, not while you sit parked, and only in space (there is no atmospheric or planetary mayday). As of 3.6.0 each variant rolls at a **raised** frequency while passive trade stations were made **less** common, so scripted maydays are now the more common station event rather than filler you rarely see. A new mayday still will not spawn within **30 km** of an existing one, so they stay spread out rather than stacking up.

The tables below list the **initial ships in each wave**. Carrier bays, distress calls, and escort launches can add finite support, but each call brings help only once and those reinforcements cannot call another wave.

## Void Walkers (VOID)

Escalates from swarm fighters into standoff hulls and finally its heaviest carriers. Medium ends on a [Kraken](VOID-Fleet#kraken); Hard stacks Kraken, [ThunderKraken](VOID-Fleet#thunderkraken), and [Leviathan](VOID-Fleet#leviathan) onto its final three waves — each with its own fighter bays and armor-breach reserves.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 2 Stingbabies, 2 StingBros | 1 Stingray, 1 Hunter, 1 Urchin B | 2 Stingrays, 1 Chordata, 1 Urchin S |
| 2 | 1 Hunter, 1 Urchin B | 1 Stingray, 1 Urchin B, 1 Urchin S, 2 StingBros | 1 Mahi, 1 Chordata, 1 Stingray |
| 3 | 1 Stingray, 2 Stingbabies | 2 Stingrays, 1 Chordata, 1 Urchin S | 1 **Kraken**, 1 Chordata, 1 Stingray |
| 4 | — | 1 Mahi, 1 Chordata, 1 Stingray | 1 **ThunderKraken**, 1 Lamprey, 1 Lamprey B |
| 5 | — | 1 **Kraken**, 1 Urchin S, 1 Urchin B | 1 **Leviathan**, 2 Stingrays, 1 Mahi |

## Poseidon's Wrath (PRTH)

*(Assaults ECHO-defended stations.)* Builds from Nymph fighters and Speartips through Hoplon carriers and Thunderbolts to a Trident-led finish.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 2 Nymphs | 1 Speartip, 2 Nymphs | 2 Thunderbolts, 3 Nymphs |
| 2 | 1 Speartip, 1 Nymph | 2 Speartips, 1 Thunderbolt | 1 Hoplon, 1 Speartip, 1 Thunderbolt |
| 3 | 1 Thunderbolt, 2 Nymphs | 1 Hoplon, 1 Speartip | 2 Hoplons, 1 Thunderbolt |
| 4 | — | 1 Hoplon, 2 Thunderbolts | 1 **Trident**, 1 Hoplon, 1 Thunderbolt |
| 5 | — | 1 **Trident**, 1 Hoplon | 1 **Trident**, 2 Hoplons, 1 Speartip |

## Gerry's Regiment (GIRR)

Converted industrial hulls give way to Captured Cruisers and, at the top, the MRC07 flagship.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 1 Modified Hauler, 1 Modified Transport | 1 Modified Hauler, 1 Modified Transport, 1 Modified Miner | 1 Modified Hauler, 3 Modified Miners |
| 2 | 1 Modified Miner, 1 Modified Merchant, 1 Modified Transport | 1 Modified Transport, 2 Modified Merchants | 1 Captured Cruiser, 1 Modified Transport, 1 Modified Merchant |
| 3 | 1 Captured Cruiser, 1 Modified Miner, 1 Modified Merchant | 1 Captured Cruiser, 1 Modified Miner, 1 Modified Merchant | 2 Captured Cruisers, 1 Modified Miner |
| 4 | — | 1 Captured Cruiser, 1 Modified Transport, 1 Modified Miner | 1 **MRC07**, 1 Modified Merchant, 1 Modified Miner |
| 5 | — | 1 **MRC07**, 1 Modified Merchant | 1 **MRC07**, 1 Captured Cruiser, 1 Modified Merchant |

## Blackmoon Allied Security Services (BASS)

Sentinel-M spawners seed the field with drones while Sentinel-G waves thicken. Against ECHO-defended stations, extra BASS Sentinel-G pressure replaces the usual late GKNT-assistance stage, preserving the established ECHO/GKNT relationship.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 1 Sentinel-M Spawner | 1 Sentinel-M Spawner, 1 Sentinel-M | 1 Sentinel-M Spawner, 2 Sentinel-Ms |
| 2 | 1 Sentinel-M Spawner, 1 Sentinel-M | 1 Sentinel-M Spawner, 2 Sentinel-Ms | 1 Sentinel-M Spawner, 3 Sentinel-Ms |
| 3 | 1 Sentinel-G, 1 Sentinel-M Spawner | 1 Sentinel-G, 1 Sentinel-M Spawner, 1 Sentinel-M | 2 Sentinel-Gs, 1 Sentinel-M Spawner, 1 Sentinel-M |
| 4 | — | 3 Sentinel-Gs | 3 Sentinel-Gs, 1 Sentinel-M Spawner, 1 Sentinel-M |
| 5 | — | 1 Sentinel-M Spawner, 2 Sentinel-Gs | 2 Sentinel-Gs, 1 Sentinel-M Spawner, 2 Sentinel-Ms |

## The Enclave (ECHO)

*(Assaults PRTH-defended stations.)* Scarab-and-freighter formations build toward heavy freighter attackers. On **Medium**, the finale still anchors on a **static Mandir siege platform**. On **Hard**, the 3.8.0 fix replaced the wave-4 and wave-5 static Mandir attackers — which were erroneously spawning a stationary trade station as an aggressor — with the mobile **Cargo Freighter B** and **Cargo Freighter B-2**, so the hardest waves now close in on you instead of sitting still.

ECHO assault ships target you for the duration of the encounter without changing ECHO's **global reputation**, which stays at its normal Neutral. Being jumped by an ECHO mayday assault does not, by itself, turn the faction hostile to you elsewhere.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 2 Scarabs | 3 Scarabs | 4 Scarabs |
| 2 | 1 Cargo Freighter, 1 Scarab | 1 Cargo Freighter, 2 Scarabs | 2 Cargo Freighters, 3 Scarabs |
| 3 | 1 Small Cargo Ship, 2 Scarabs | 1 Cargo Freighter, 1 Small Cargo Ship, 2 Scarabs | 2 Cargo Freighters, 1 Small Cargo Ship, 4 Scarabs |
| 4 | — | 2 Cargo Freighters, 3 Scarabs | 1 **Cargo Freighter B**, 2 Cargo Freighters, 3 Scarabs |
| 5 | — | 1 static **Mandir**, 3 Scarabs | 1 **Cargo Freighter B-2**, 3 Cargo Freighters, 4 Scarabs |

## A note on GKNT

Golden Knights do **not** field a station-mayday assault ladder, by design. GKNT is a Neutral police/protection faction that opposes hostile actors rather than raiding stations, so it never appears as an aggressor here. It still shows up through its normal protection and support mechanics and its established relationship with ECHO — see [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters#golden-knights).

## Clearing waves and rewards

- **A wave clears when the station stops detecting active attackers.** This includes the listed manifest and anything its ships launched or called in (carrier fighters, distress backup, escorts). The station polls the current wave over a directed **30 km** command handshake; after roughly 15 seconds with no response, the next wave arrives. A surviving carrier or called-in reinforcement keeps the wave open. The former 12 km broadcast could lose a still-living attacker during a mobile fight and incorrectly release later waves; every ECHO/PRTH attacker combination now uses the 30 km directed handshake.
- **Disarmed attackers stop holding the wave.** If an attacker loses all of its working weapons, it drops out of the wave check even while its hull is still intact and drifting — so a crippled straggler that has floated out of reach no longer stalls your progress. You can still mop it up afterward; it just won't hold the next wave hostage.
- **A stuck wave advances on its own.** As a last-resort failsafe, if a wave somehow can't clear — an attacker that is still armed but has become unreachable, for instance — the station force-advances the defense on a timer measured from when the wave arrived: roughly **15 minutes on Easy, 20 on Medium, 30 on Hard**. If a wave ever drags long enough to look stuck, the station broadcasts the time remaining until it auto-advances, so a lull reads as "hold the line," not "broken."
- **Sensor chatter names the wave.** The station calls out the actual incoming ships and their exact counts for each wave, so you can read what's coming before it arrives.
- **Encounters stay out of each other's way.** Nearby maydays are spaced apart, and any wave carrying a boss carrier keeps a wide buffer from other boss carriers, so overlapping fights don't confuse one another's wave checks.

Rewards scale with difficulty. Easy uses the station's existing Easy reward pool. Medium and Hard use separate pools with component ranges scaled from the existing Medium ranges, plus credits and assistance kits:

| Difficulty | Reward |
|---|---|
| Easy | Existing Easy station reward |
| Medium | 1.5× the existing Medium item ranges, 3 – 6 million credits, and 8 – 15 assistance kits |
| Hard | 2× the existing Medium item ranges, 4 – 8 million credits, 10 – 20 assistance kits, and a low chance for Tech16x, PrototechFrame, or Tech32x |

The Hard completion pod is one of only two places rare chase materials can appear; the other is the designated reward container aboard a naturally spawned elite ship. Ships arriving inside mayday waves use controlled reinforcement cargo instead—even elite hulls arrive without chase materials or jackpot-credit rolls. See [Loot and Salvage](Loot-and-Salvage#elite-and-event-rewards).

## Boss carriers in the hardest waves

The heavy hulls anchoring Medium and Hard finales carry finite fighter screens and reserves. Each can deploy once:

- **Kraken** — two finite Stingbaby deployments plus one heavy call after its armor is breached.
- **ThunderKraken** — two separate StingBro deployments, then **2 Lamprey B** after an armor breach.
- **Leviathan** — two paired Stingray/Chordata wing deployments, then **1 Mahi and 2 Lamprey B** after an armor breach.

Full mechanics are on the [Void Walkers reinforcements](Reinforcements-and-Specialty-Encounters#void-walkers) section and each ship's [VOID Fleet](VOID-Fleet) entry.
