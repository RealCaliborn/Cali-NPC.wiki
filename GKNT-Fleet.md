[Home](Home)

# Golden Knights Fleet

Golden Knight fighters replenish their weapons during active encounters. They are normally neutral responders; their appearance does not by itself mean the player is the target. Container layouts listed under player intel describe installed storage, not a guaranteed loot manifest.

## Saber Heavy Fighter

*A police interceptor built to arrive fast and settle the argument nearby.*

**Specs:** Small-grid ship, ~600 blocks; shield fitted at spawn (no built-in shields).

**Role / tier:** heavy responder, **D tier**, **3,900 known DPS + TBD**. It brawls at fighter distance, escorting merchants or arriving with a Swallow after a support call. Standard attack passes close to about **900 m** and break off beyond **1,000 m**; protection responses may engage at **500–600 m** and disengage beyond **2,000 m**.

| Weapon | Count | Maximum range | Ammunition | DPS contribution |
|---|---:|---|---|---:|
| Fixed 10MJ Plasma Cannon | 4 | Unresolved | Plasma ammunition | TBD |
| Gatling Gun / Turret | 2 | 800 m | 25×184 mm NATO | 1,000 |
| 30mm Rotary Cannon | 1 | 2,200 m | Gatling ammunition | 2,500 |
| Rocket Launcher | 2 | 1,000 m | 200 mm missiles | 400 |

This small-grid fighter relies on speed and attack geometry rather than capital armor. Useful salvage is concentrated in compact weapons, thrusters, power, and control systems. The 4× Fixed 10MJ Plasma Cannon mounts collide with a same-named WeaponDefinition in the same dependency mod that has RateOfFire=1/ShotsInBurst=1 — it looks non-functional or a placeholder, so no reliable DPS is derived for it yet; treat fighter passes as dangerous until it's verified in play.

**Player intel:** An NPC-grade shield system is fitted to this ship when it spawns. Container layout: 2 smaller cargo containers. Where you may meet it: space patrols, mayday jumps, reputation-based helper encounters, and merchant protection responses.

## Swallow Light Fighter

*A light helper whose four blasters make it more dangerous than its missile figure suggests.*

**Specs:** Small-grid ship, ~200 blocks; shield fitted at spawn (no built-in shields).

**Role / tier:** light responder, **D tier**, **8,200 DPS**. It uses close fighter passes and may jump into mayday fights or appear alone as an allied helper at sufficient reputation. Standard attack passes close to about **900 m** and break off beyond **1,000 m**; protection responses may engage at **500–600 m** and disengage beyond **2,000 m**.

| Weapon | Count | Maximum range | Ammunition | DPS contribution |
|---|---:|---|---|---:|
| EX-Blaster | 4 | 1,200 m | Energy-bolt projectiles | 8,000 |
| Rocket Launcher | 1 | 1,000 m | 200 mm missile | 200 |

The hull is a small-grid interceptor, not a damage sponge. Salvage value lies in its compact flight, weapon, and power hardware.

**Player intel:** An NPC-grade shield system is fitted to this ship when it spawns. Container layout: 1 smaller cargo container. Where you may meet it: mayday jumps, reputation-based helper encounters, and merchant protection responses.

## The Sword of Justice

*A heavily armored capital ship flying Golden Knights colors — this is the law showing up in force.*

**Specs:** Large-grid ship, 2,194 blocks, single Remote Control; shield fitted at spawn (no built-in shields). Carries a jump drive, the only Golden Knights ship that does.

**Role / tier:** capital flagship, **B tier** by measured firepower (**202,132 known DPS, several mounts still unverified**), but treated by the encounter itself as boss-tier — it has its own encounter-spacing rule, separate from the shared one Poseidon's Wrath's Trident and Void Walkers' Kraken/Leviathan use. That means a second Sword of Justice won't spawn nearby, but it doesn't coordinate with the other factions' bosses at all — a Trident or Kraken encounter can still turn up independently, at the same time. Its autopilot is modeled on Poseidon's Wrath's standoff-capital pattern, so expect it to hold range and lean on railguns and guided weapons rather than closing to brawl; exact engagement distances are unverified. It appears extremely rarely: as a natural deep-space encounter, or as an exceptionally rare reward at the very top of the Golden Knights reputation ladder (see [GKNT](GKNT)).

| Weapon | Count | Maximum range | Ammunition | DPS contribution |
|---|---:|---|---|---:|
| T1 PDX Laser | 16 | 2,500 m | Energy beam | 96,000 |
| Discoball Laser AMS | 4 | 1,500 m | Energy beam | 57,600 |
| 150mm Railgun Turret | 4 | 4,000 m | Railgun turret | 24,000 |
| Nova Strike Turret (3-barrel) | 4 | 4,500 m, will not engage inside 500 m | Plasma | 18,332 |
| 75mm Railgun Turret | 2 | 3,000 m | Railgun | 6,200 |
| T1 Gimbal Laser Armored | 8 | Unverified | Energy beam (unverified variant) | Unverified |
| Gladius Heavy Laser | 4 | Laser 2,500 m; ion 750 m | Dual energy beams | Unverified |

Heavily plated for a Golden Knights hull — hundreds of heavy armor blocks make this the toughest thing the faction fields, not a fast interceptor. Salvage priorities are the railgun and plasma turrets, the jump drive, and intact power/thrust systems. This ship predates the `.wiki-build/ship-facts/` extraction pass and its figures are kept as-is from the prior doc; the T1 Gimbal Laser Armored and Gladius Heavy Laser mounts remain genuinely unverified for this specific hull rather than assumed equal to the general weapon reference.

**Player intel:** An NPC-grade shield system is fitted to this ship when it spawns. Where you may meet it: an extremely rare natural encounter in deep space, or an extremely rare reward for the highest Golden Knights reputation standing.
