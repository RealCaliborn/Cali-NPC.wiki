[Home](Home)

# Spawn Manipulations

Cali-NPC ships are not flown exactly as their prefabs are built. When a ship spawns, Modular Encounters Systems applies a **manipulation profile** that rewrites parts of the grid on the spot: it boosts thrust and turn rate, injects a defense shield, and reconfigures every turret. This page documents what those manipulations do and which ships receive them. For the shields themselves see [Defense Shields](Defense-Shields); for turret behavior in combat see [Targeting and Detection](Targeting-and-Detection) and [WeaponCore](WeaponCore).

## How manipulations attach

A spawn group can name one or more manipulation profiles with `ManipulationProfiles`. The mod defines seven profiles in `Manipulations.sbc`: one propulsion profile per faction, plus a shared visual profile. The propulsion profiles are attached to spawns as follows:

| Profile | Attach count |
|---|---|
| `MES-Manipulation-PropulsionVOID` | 133 |
| `MES-Manipulation-PropulsionPRTH` | 145 |
| `MES-Manipulation-PropulsionGIRR` | 134 |
| `MES-Manipulation-PropulsionECHO` | 110 |
| `MES-Manipulation-PropulsionBASS` | 93 |
| `MES-Manipulation-PropulsionGKNT` | 27 |
| `MES-Manipulation-Visual` | 1 |

Faction propulsion profiles are attached on 651 faction encounter references; the separate visual profile is attached once. The small remainder are reward/set-dressing definitions rather than normal flown encounters. Golden Knight ships receive the same thrust, gyro, shield, and turret treatment as the rest of the fleet; their profile is identical in value to the Void Walker profile.

## What the propulsion profiles do

The six faction propulsion profiles are nearly identical. Each one applies the following to a ship as it spawns:

### Thrust and handling

- **Thruster swap.** As the ship spawns, its standard thrusters are swapped for the spawner's special NPC thrusters: the stock ion, sci-fi ion, warfare ion, atmospheric, and hydrogen thrusters, and their 2x/4x/8x tiered versions. Position, facing, and paint are kept. Armored (AQD) thrusters, flat atmospheric thrusters, Prototech thrusters, and modded drives such as Epstein drives have no NPC version and stay as built. Across the current fleet about 84 percent of thruster blocks are swapped.
- **Special thruster configuration** is switched on for those NPC thrusters, and they are restricted to NPC ownership.
- Each swapped thruster is given a **force multiplier of 32** (Poseidon's Wrath uses **24**) while its **power draw is cut to 1 percent** (`PowerMultiply 0.01`). The result is ships that accelerate hard without starving the rest of the grid of power. Thrusters that stay as built keep their normal force, so a few hulls whose main drives are armored or modded accelerate hard sideways but only at normal strength along those drives.
- **Salvage:** swapped ion-type thrusters (ion, sci-fi ion, and warfare) return scrap metal in place of their thruster components, plus their normal plates, construction components, and tubes; swapped tiered thrusters no longer return Tech components. Swapped hydrogen and atmospheric thrusters return ordinary components. The [Loot and Salvage](Loot-and-Salvage) Tech table already excludes them.
- **Gyroscope multiplier of 16**, so ships turn far faster than their built gyros alone would allow.

This tuning is why NPC ships out-accelerate and out-turn a player grid of similar size: their mobility is boosted at spawn rather than being a property of the hull you salvage.

### Defense shield

- `AddDefenseShieldBlocks` injects an NPC-grade defense shield into the grid. Because the shield is added by the spawn system, it works without the line-of-sight requirement a player-built shield has. See [Defense Shields](Defense-Shields) for capacity and recharge behavior.

### Turret reconfiguration

Every turret on the ship is reset to a common configuration:

- **Turret range 11,000 m.**
- **Idle rotation off** (turrets do not sweep when they have no target).
- **Targets small grids and large grids**, but **not meteors** and **not neutrals** — NPC turrets will not fire on a neutral player or on incoming meteors.

## The visual profile

`MES-Manipulation-Visual` is a cosmetic profile applied to a small number of spawns. It:

- **Skins a random 0 to 95 percent** of the ship's blocks with weathered textures (`Rusty_Armor`, `Battered_Armor`, `Heavy_Rust_Armor`), so no two spawns look identical.
- **Shifts block colour hue** by a random amount.
- Carries a block-build-state reduction setting that is **disabled** (`ReduceBlockBuildStates:false`), so ships do not spawn pre-damaged from this profile.

## Suppressor fields (armor-block replacement)

Separately from the manipulation profiles above, some spawn groups set `ReplaceArmorBlocksWithModules`, which swaps a designated armor block on the grid for a functional module as the ship spawns. Cali-NPC uses this to inject **suppressor fields** — area-effect blocks from Modular Encounters Systems itself that disable a player capability while you are inside their range:

| Suppressor | Effect (from the block definition) | Who carries it |
|---|---|---|
| **Jetpack Suppression Field** | Suppresses the operation of jetpacks in range | 147 VOID/BASS-owned groups (80 VOID, 67 BASS), covering the current encounter rosters; multi-faction mayday/escort groups can apply the group-level replacement to accompanying grids too |
| **Energy Suppression Field** | Depletes engineer-suit energy if you get close | 1 Void Walkers group |
| **Nanobot Suppression Field** | Suppresses nanite/nanobot build-and-repair technologies in range — an anti-repair/anti-salvage measure | 2 Gerry's Regiment groups |

The jetpack field is the widespread one: get close to a Void Walkers or BASS ship and you cannot simply fly past its guns to board or flank. It is not unique to BASS — the Void Walkers fleet actually carries it more widely. Because the module is added by the spawn system in place of an armor block, it is present on the spawned NPC hull but is not part of the prefab you salvage.

## Why it matters to players

- A freshly disabled hull you board will not have the spawn-time thrust and gyro multipliers once it is yours; those are NPC-only tuning. Its swapped NPC thrusters also switch themselves off once a player owns the grid, so a captured ship moves only on any thrusters that were never swapped until you replace the rest.
- The injected shield is not a lootable block layout you can rely on finding intact.
- Because turrets are set not to target neutrals, staying neutral with a faction genuinely stops its turrets from engaging you, which ties directly into [Reputation](Reputation).

## Verification

All values are read directly from `Data/Encounters/Manipulations/Manipulations.sbc`, the `ManipulationProfiles` references across the mod's spawn groups, and the `ReplaceArmorBlocksWithModules` / `ModulesForArmorReplacement` settings for the suppressor fields. Behavior is confirmed structurally against the definitions, not by live playtesting.
