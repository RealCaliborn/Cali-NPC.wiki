[Home](Home)

# Station Maydays

Some PRTH and ECHO stations broadcast a mayday when a hostile faction moves in to assault them. Answering it means travelling to the station and holding off a series of attack waves; clear them all and the station pays out. A defended station can be assaulted by several factions, with Easy, Medium, and Hard variants.

For where the ships in these waves sit on the firepower ladder, see [Danger Scale](Danger-Scale). For the broader set of reinforcement mechanics the waves lean on, see [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters). For the base encounter types, see [Encounters](Encounters).

## How an assault is chosen

- **Defended stations:** PRTH and ECHO both field station variants that can send a mayday.
- **Who attacks whom:**
  - **PRTH-defended stations** can be assaulted by **VOID, ECHO, GIRR, or BASS**.
  - **ECHO-defended stations** can be assaulted by **VOID, PRTH, GIRR, or BASS**.
  - GKNT never assaults a station (see [GKNT below](#a-note-on-gknt)).
- **Configured difficulty bands:** the definitions contain the following values, measured within 10 km, but their MES threat checks are disabled. These values currently do not restrict which variant can spawn:

| Difficulty | Threat within 10 km | Waves |
|---|---|---:|
| Easy | 1,000 – 1,999 | 3 |
| Medium | 2,000 – 4,999 | 5 |
| Hard | 5,000 + | 5 |

MES selects among otherwise eligible variants using normal encounter selection and relative frequency weights. Do not infer the wave count from nearby threat alone.

The tables below list the **initial ships in each wave**. Native ship mechanics — carrier fighter bays, distress calls, escort launches, boss reinforcements — fire on top of these, so a wave can field considerably more than its listed manifest.

## Void Walkers (VOID)

Escalates from swarm fighters into standoff hulls and finally its heaviest carriers. Medium ends on a Kraken; Hard stacks Kraken, [ThunderKraken](VOID-Fleet#kraken-and-thunderkraken), and [Leviathan](VOID-Fleet#leviathan) onto its final three waves — each with its own fighter bays and armor-breach reserves.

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
| 1 | 2 Nymphs | 1 Speartip, 2 Nymphs | 2 Thunderbolts, 4 Nymphs |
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

Sentinel-M spawners seed the field with drones while Sentinel-G waves thicken. Against ECHO-defended stations, the assault's usual late GKNT-assistance stage is replaced by extra BASS Sentinel-G pressure, to keep the established ECHO/GKNT relationship intact.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 1 Sentinel-M Spawner | 1 Sentinel-M Spawner, 1 Sentinel-M | 1 Sentinel-M Spawner, 2 Sentinel-Ms |
| 2 | 1 Sentinel-M Spawner, 1 Sentinel-M | 1 Sentinel-M Spawner, 2 Sentinel-Ms | 1 Sentinel-M Spawner, 3 Sentinel-Ms |
| 3 | 1 Sentinel-G, 1 Sentinel-M Spawner | 1 Sentinel-G, 1 Sentinel-M Spawner, 1 Sentinel-M | 2 Sentinel-Gs, 1 Sentinel-M Spawner, 1 Sentinel-M |
| 4 | — | 3 Sentinel-Gs | 3 Sentinel-Gs, 1 Sentinel-M Spawner, 1 Sentinel-M |
| 5 | — | 1 Sentinel-M Spawner, 2 Sentinel-Gs | 2 Sentinel-Gs, 1 Sentinel-M Spawner, 2 Sentinel-Ms |

## The Enclave (ECHO)

*(Assaults PRTH-defended stations.)* Scarab-and-freighter formations build toward **static Mandir siege platforms** — stationary, heavily built emplacements dropped in as dedicated fixed spawns, with their Scarab and freighter escorts staying mobile around them.

ECHO assault ships target you for the duration of the encounter without changing ECHO's **global reputation**, which stays at its normal Neutral. Being jumped by an ECHO mayday assault does not, by itself, turn the faction hostile to you elsewhere.

| Wave | Easy | Medium | Hard |
|---:|---|---|---|
| 1 | 2 Scarabs | 3 Scarabs | 4 Scarabs |
| 2 | 1 Cargo Freighter, 1 Scarab | 1 Cargo Freighter, 2 Scarabs | 2 Cargo Freighters, 3 Scarabs |
| 3 | 1 Small Cargo Ship, 2 Scarabs | 1 Cargo Freighter, 1 Small Cargo Ship, 2 Scarabs | 2 Cargo Freighters, 1 Small Cargo Ship, 4 Scarabs |
| 4 | — | 2 Cargo Freighters, 3 Scarabs | 1 static **Mandir**, 2 Cargo Freighters, 3 Scarabs |
| 5 | — | 1 static **Mandir**, 3 Scarabs | 1 static **Mandir**, 3 Cargo Freighters, 4 Scarabs |

## A note on GKNT

Golden Knights do **not** field a station-mayday assault ladder, by design. GKNT is a Neutral police/protection faction that opposes hostile actors rather than raiding stations, so it never appears as an aggressor here. It still shows up through its normal protection and support mechanics and its established relationship with ECHO — see [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters#golden-knights).

## Clearing waves and rewards

- **A wave clears when the station stops detecting survivors from it.** The station polls for any surviving ship the wave brought — the listed manifest *and* anything its ships launched or called in (carrier fighters, distress backup, escorts). The next wave arrives after roughly 15 seconds with no response. Leaving a carrier or a called-in reinforcement alive keeps the wave open.
- **Sensor chatter names the wave.** The station calls out the actual incoming ships and their exact counts for each wave, so you can read what's coming before it arrives.
- **Encounters stay out of each other's way.** Nearby maydays are spaced apart, and any wave carrying a boss carrier keeps a wide buffer from other boss carriers, so overlapping fights don't confuse one another's wave checks.

Rewards scale with difficulty. Easy keeps the station's existing Easy reward pool. Medium and Hard don't stack on that loot — they draw from their own reward pools, with the component ranges scaled up from the station's existing Medium ranges, plus credits and assistance kits:

| Difficulty | Reward |
|---|---|
| Easy | Existing Easy station reward |
| Medium | 1.5× the existing Medium item ranges, 3 – 6 million credits, and 8 – 15 assistance kits |
| Hard | 2× the existing Medium item ranges, 4 – 8 million credits, and 10 – 20 assistance kits |

## Boss carriers in the hardest waves

The heavy hulls that anchor Medium and Hard finales aren't one-shot spawns — they run active carrier and reserve systems that keep feeding the fight until the parent ship dies:

- **Kraken** — its standard two-bay Stingbaby carrier plus a one-time heavy call after its armor is breached.
- **ThunderKraken** — two independent StingBro replacement bays (up to six launches per bay over the fight), then **2 Lamprey B** after an armor breach.
- **Leviathan** — two independent paired Stingray/Chordata wings (up to four wing launches per bay), then **1 Mahi and 2 Lamprey B** after an armor breach.

Full mechanics are on the [Void Walkers reinforcements](Reinforcements-and-Specialty-Encounters#void-walkers) section and each ship's [VOID Fleet](VOID-Fleet) entry.
