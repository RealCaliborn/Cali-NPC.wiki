[Home](Home)

# Loot and Salvage

Rewards come in three broad forms: assigned cargo in merchant or raider holds, dedicated event reward objects, and intact components left in wrecks. Contents can be randomized at spawn, so the wiki does not promise a fixed manifest where the data defines a container family rather than exact items.

## Spawn-profile ship loot

Ship cargo is assigned by the spawn group's configured Easy, Medium, Hard, reinforcement, or special-purpose loot profile—not just by the hull model. The current payload does not enable MES threat-score checks, so those profile names describe reward bands rather than a live player-strength gate. The six factions use different flavors while sharing the same broad value bands:

| Faction | Typical cargo character |
|---|---|
| ECHO | Electronics, computers, and AI-industry supplies |
| PRTH | Mixed military and industrial stores |
| GIRR | Salvaged, stolen, and bulk industrial material |
| VOID | Reactor, uranium, and exotic technology supplies |
| GKNT | Police/military components and credits |
| BASS | Weapons, ammunition, and military supplies |

GIRR, VOID, and ECHO storage also has distinct roles. Ordinary holds receive cargo; lockers and locker rooms receive personal supplies; weapon racks and armories receive weapons with matching ammunition. Exact locker, armory, and elite-container assignments take priority over the general cargo fallback. PRTH station DLC armory lockers and the existing ECHO/PRTH trade-store inventories are deliberately unchanged.

Every faction's Easy, Medium, and Hard cargo pool can also roll **Exotic Tech (Tech8x)** — more in each higher band. It was added in 3.8.4 so that, together with salvage, the Tech you can earn from each faction's ships is about a fifth higher than before.

Contents are rolled when a fresh encounter spawns. They are probabilistic, so a difficulty band describes the pool rather than guaranteeing every listed category in every container.

The fifteen hulls added in 3.8.0 are wired into this same spawn-profile system using their faction's flavor and storage roles; they do not introduce a new reward pool. The rare chase-technology jackpots remain confined to the natural elite ships and the Hard station-mayday completion pod described below — the new hulls do not carry them.

## Elite and event rewards

Naturally spawned boss and elite ships carry a designated **Reward Container**:

- GIRR **MRC07**
- GIRR **Captured Cruiser**
- PRTH **Trident**
- VOID **Leviathan**
- VOID **Kraken**
- VOID **ThunderKraken**
- GKNT **The Sword of Justice**

The VOID **Chordata** is not an elite reward ship.

These elite containers can roll the rare chase materials **Tech16x**, **PrototechFrame**, and **Tech32x**, alongside the top-tier reward pool. Called reinforcements—including copies of those elite hulls—do **not** receive the elite jackpot. Reinforcement cargo uses a strong controlled pool without chase materials or jackpot-credit rolls.

ECHO and Poseidon's Wrath station maydays create a passive **Salvage and Incentive Loot Pod** on completion. Easy uses its Easy reward pool. Medium uses 1.5 times the Medium component ranges plus 3–6 million credits and 8–15 assistance kits. Hard uses twice the Medium component ranges plus 4–8 million credits and 10–20 assistance kits; it is the only station-completion tier that can roll the three chase materials above. The **Mayday Container** is an event controller rather than a reward cache and has no cargo container.

## What is worth stripping

| Hull class | High-value recovery priorities |
|---|---|
| Small fighters and swarm craft | Compact weapons, thrusters, power, gyros, control blocks |
| Cargo ships and converted civilian hulls | Cargo systems, connectors, power, propulsion, surviving weapons |
| Missile and torpedo ships | Launch systems and intact supporting components; treat unexploded ordnance carefully |
| Laser and railgun ships | Weapon blocks, power generation, cooling/conveyor support where present |
| Heavy combatants | Reactors, jump/propulsion systems, heavy armor components, capital weapons |
| Stations | Store/cargo infrastructure, power, production, defenses—subject to reputation consequences |
| Bosses | Capital artillery, drone hardware, reactors, propulsion, rare large-grid systems; withdraw before death explosions |

## Tech components

Many ships use tiered block variants containing **Tech components**; grinding them returns Common Tech (Tech2x), Rare Tech (Tech4x), or Exotic Tech (Tech8x) 1:1 with the construction cost. Some ships also carry vanilla **Prototech** blocks (frames, panels, gyros, thrusters, etc.). Those blocks do not reduce to a simple Tech component count (see note below), so the table lists raw block counts separately. Thrusters the spawner swaps for its NPC versions (see [Spawn Manipulations](Spawn-Manipulations)) return no Tech and are excluded from these counts.

| Ship | Faction | Tech salvage | Prototech blocks |
|---|---|---|---|
| Typhon | PRTH | 5,303 Tech8x | — |
| Aetos Dios | PRTH | 520 Tech4x; 3,618 Tech8x | LargePrototechJumpDrive x4 |
| AI-Overlord | BASS | 150 Tech2x; 600 Tech4x; 2,852 Tech8x | — |
| Sentinel Factory | BASS | 228 Tech2x; 2,660 Tech8x | — |
| Sentinel-A | BASS | 750 Tech2x; 128 Tech4x; 2,520 Tech8x | — |
| Apollo | PRTH | 600 Tech2x; 360 Tech4x; 2,440 Tech8x | — |
| Patrol Gunboat D | GKNT | 450 Tech2x; 752 Tech4x; 1,420 Tech8x | — |
| Sentinel-B | BASS | 1,340 Tech4x; 1,104 Tech8x | — |
| Modified Tanker | GIRR | 228 Tech2x; 510 Tech4x; 1,036 Tech8x | — |
| Captured Roacher | GIRR | 454 Tech2x; 310 Tech4x; 910 Tech8x | — |
| Modified Scout | GIRR | 302 Tech2x; 790 Tech8x | — |
| Artemis | PRTH | 114 Tech2x; 260 Tech4x; 666 Tech8x | — |
| Lion Fish | VOID | 2,080 Tech2x; 1,460 Tech4x; 360 Tech8x | — |
| Cargo Freighter B | ECHO | 528 Tech2x; 280 Tech4x; 176 Tech8x | — |
| Cargo Freighter B-2 | ECHO | 528 Tech2x; 280 Tech4x; 176 Tech8x | — |
| Luxury Yacht | ECHO | 44 Tech4x; 140 Tech8x | — |
| ThunderKraken | VOID | 9,136 Tech8x | — |
| MRC07 | GIRR | 4,457 Tech8x | — |
| Captured Cruiser | GIRR | 141 Tech2x; 4,030 Tech8x | — |
| Modified Merchant | GIRR | 2,632 Tech8x | — |
| Kraken | VOID | 2,400 Tech8x | LargeBlockPrototechThruster x4 |
| Trident | PRTH | 2,360 Tech8x | LargeBlockPrototechThruster x1, LargePrototechAssembler x2 |
| Leviathan | VOID | 1,980 Tech8x | — |
| Modified Battleship | GIRR | 4,875 Tech2x; 1,934 Tech4x; 1,700 Tech8x | — |
| Modified Miner | GIRR | 1,649 Tech8x | — |
| Modified Hauler | GIRR | 8 Tech2x; 1,596 Tech8x | — |
| Bulk Freighter | PRTH | 1,338 Tech8x | LargePrototechJumpDrive x1 |
| Modified Transport | GIRR | 1,214 Tech8x | — |
| Repurposed Passenger Transport | GIRR | 1,124 Tech8x | — |
| Garbage Dump | GIRR | 422 Tech2x; 720 Tech4x; 780 Tech8x | LargeBlockPrototechBattery x2, LargeBlockPrototechGyro x12 |
| Hoplon | PRTH | 880 Tech8x | — |
| Sentinel-M | BASS | 877 Tech2x | — |
| Modified Cargo Hauler | GIRR | 850 Tech8x | — |
| Lamprey | VOID | 838 Tech8x | — |
| Lamprey B | VOID | 822 Tech8x | — |
| Xiphos | PRTH | 480 Tech2x; 192 Tech4x; 608 Tech8x | LargeBlockPrototechGyro x8 |
| DroneCarrier-B | BASS | 842 Tech2x; 718 Tech4x; 780 Tech8x | — |
| Sentinel-C | BASS | 300 Tech2x; 336 Tech4x; 508 Tech8x | — |
| The Sword of Justice | GKNT | 674 Tech2x; 1,024 Tech4x; 520 Tech8x | — |
| Patrol Gunboat A | GKNT | 422 Tech2x; 630 Tech4x; 520 Tech8x | — |
| Patrol Gunboat B | GKNT | 422 Tech2x; 630 Tech4x; 520 Tech8x | — |
| Patrol Gunboat C | GKNT | 422 Tech2x; 630 Tech4x; 520 Tech8x | — |
| Scarab | ECHO | 5 Tech2x; 248 Tech8x | — |
| Thunderbolt | PRTH | 608 Tech8x | — |
| Stingray | VOID | 150 Tech2x; 390 Tech8x | — |
| Chordata | VOID | 520 Tech8x | — |
| Horror | VOID | 716 Tech2x; 216 Tech4x; 520 Tech8x | — |
| Eradicator | PRTH | 16 Tech2x; 707 Tech4x; 520 Tech8x | — |
| Modified Surveyor | GIRR | 662 Tech2x; 152 Tech4x; 370 Tech8x | — |
| Sentinel-D | BASS | 150 Tech2x; 320 Tech4x; 368 Tech8x | — |
| Sentinel-E | BASS | 150 Tech2x; 320 Tech4x; 368 Tech8x | — |
| Sentinel-F | BASS | 150 Tech2x; 320 Tech4x; 368 Tech8x | — |
| Wraith | VOID | 816 Tech2x; 40 Tech4x; 260 Tech8x | — |
| Minotaur | PRTH | 481 Tech2x; 416 Tech4x; 260 Tech8x | LargeBlockPrototechGyro x2 |
| Bird Of Prey | PRTH | 424 Tech4x; 174 Tech8x | — |
| Mahi | VOID | 80 Tech2x; 402 Tech8x | — |
| Speartip | PRTH | 328 Tech8x | LargeBlockPrototechGyro x2 |
| Class B Probe | GIRR | 183 Tech8x | — |
| The Crown (Trade Station) | PRTH | 20 Tech2x; 130 Tech8x | — |
| Nymph | PRTH | 132 Tech2x | — |
| Urchin B | VOID | 132 Tech8x | — |
| Urchin S | VOID | 132 Tech8x | — |
| Hunter | VOID | 130 Tech8x | — |
| Class A Probe | GIRR | 108 Tech8x | — |
| Stingbaby | VOID | 100 Tech2x | — |
| Speartip-FG | PRTH | 88 Tech8x | LargeBlockPrototechBattery x4 |
| StingBro | VOID | 88 Tech2x | — |
| Swallow Light Fighter | GKNT | 32 Tech4x; 14 Tech8x | — |
| Saber Heavy Fighter | GKNT | 66 Tech8x | — |
| Zenith Trade Hub | PRTH | 20 Tech2x; 44 Tech8x | — |
| Zenith Trade Hub (Trade Station) | PRTH | 20 Tech2x; 44 Tech8x | — |
| Cargo Hauler | PRTH | 44 Tech8x | — |
| Sentinel-G | BASS | — | — |
| Cargo Freighter | ECHO | — | — |
| Mandir | ECHO | 226 Tech2x; 2,090 Tech4x; 315 Tech8x | — |
| Port Royal | ECHO | 226 Tech2x; 2,090 Tech4x; 315 Tech8x | — |
| Small Cargo Ship | ECHO | — | — |
| Mandir (Trade Station) | ECHO | 226 Tech2x; 2,090 Tech4x; 315 Tech8x | — |
| Port Royal (Trade Station) | ECHO | 226 Tech2x; 2,090 Tech4x; 315 Tech8x | — |

**About Prototech:** these vanilla blocks—found on Xiphos, Garbage Dump, Kraken, Trident, Bulk Freighter, Speartip, Speartip-FG, and Minotaur—do not grind back into their own component. Most build components instead convert to a **Prototech Scrap** ingot, and the blocks have a reduced disassembly yield. The counts identify ships with Prototech-tier hardware worth stripping, not precise salvage totals.

## Risk and ownership

Salvage is not reputation-neutral. Damaging or grinding neutral ECHO property reduces ECHO standing and can also harm Golden Knight relations; Poseidon's Wrath's relationship likewise responds to player conduct. A disabled grid may still have live turrets, armed warheads, nuclear torpedoes, drones, or arriving reinforcements. Kraken contains **8 armed warheads**; Leviathan, MRC07, Kraken, Trident, Chordata, Lamprey, Lamprey B, Hoplon, Garbage Dump, and The Sword of Justice carry Shiva nuclear weapons. Boss cores can explode on death.

NPC weapons replenish while the encounter is active. That is a combat rule, not a loot guarantee. Plan salvage around blocks and legitimate container rewards rather than assuming a particular ammunition quantity.

Some grids also spawn with a **suppressor field** that works against salvage directly: a Gerry's Regiment group carries a **nanobot suppression field** that disables nanite/nanobot build-and-repair systems in range, so a nanobot grinder or welder may stop working next to it. Void Walkers and BASS hulls instead field a jetpack-suppression field, and one Void Walkers group an engineer-suit energy drain. See [Spawn Manipulations](Spawn-Manipulations#suppressor-fields-armor-block-replacement).
