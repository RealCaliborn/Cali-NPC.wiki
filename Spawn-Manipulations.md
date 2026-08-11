[Home](Home)

# Spawn Manipulations

Cali-NPC ships are not flown exactly as their prefabs are built. When a ship spawns, Modular Encounters Systems applies a **manipulation profile** that rewrites parts of the grid on the spot: it boosts thrust and turn rate, injects a defense shield, and reconfigures every turret. This page documents what those manipulations do and which ships receive them. For the shields themselves see [Defense Shields](Defense-Shields); for turret behavior in combat see [Targeting and Detection](Targeting-and-Detection) and [WeaponCore](WeaponCore).

## How manipulations attach

A spawn group can name one or more manipulation profiles with `ManipulationProfiles`. The mod defines seven profiles in `Manipulations.sbc`: one propulsion profile per faction, plus a shared visual profile. The propulsion profiles are attached to spawns as follows:

| Profile | Attach count |
|---|---|
| `MES-Manipulation-PropulsionVOID` | 102 |
| `MES-Manipulation-PropulsionPRTH` | 93 |
| `MES-Manipulation-PropulsionGIRR` | 90 |
| `MES-Manipulation-PropulsionECHO` | 76 |
| `MES-Manipulation-PropulsionBASS` | 37 |
| `MES-Manipulation-PropulsionGKNT` | 24 |
| `MES-Manipulation-Visual` | 2 |

Every faction attaches its own propulsion profile to all of its spawn groups, including its triggered reinforcement, helper, and mayday groups. Golden Knight ships receive the same thrust, gyro, shield, and turret treatment as the rest of the fleet; their profile is identical in value to the Void Walker profile.

## What the propulsion profiles do

The five active propulsion profiles are nearly identical. Each one applies the following to a ship as it spawns:

### Thrust and handling

- **Special thruster configuration** is switched on, then ion, atmospheric, and hydrogen thrust are each restricted to the ship's special NPC thrusters.
- Each thrust type is given a **force multiplier of 32** (Poseidon's Wrath uses **24**) while its **power draw is cut to 1 percent** (`PowerMultiply 0.01`). The result is ships that accelerate hard without starving the rest of the grid of power.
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

## Why it matters to players

- A freshly disabled hull you board will not have the spawn-time thrust and gyro multipliers once it is yours; those are NPC-only tuning.
- The injected shield is not a lootable block layout you can rely on finding intact.
- Because turrets are set not to target neutrals, staying neutral with a faction genuinely stops its turrets from engaging you, which ties directly into [Reputation](Reputation).

## Verification

All values are read directly from `Data/Encounters/Manipulations/Manipulations.sbc` and the `ManipulationProfiles` references across the mod's spawn groups. Behavior is confirmed structurally against the definitions, not by live playtesting.
