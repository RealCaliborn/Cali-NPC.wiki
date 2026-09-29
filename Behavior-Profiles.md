[Home](Home)

# Behavior Profiles

This page documents the RivalAI **behavior** layer that drives every combat ship in Cali-NPC V3: which behavior classes the mod uses, how many ships use each, and the behavior-level settings that decide whether a ship uses fixed guns or turrets, how it replenishes ammo, and how it links to its flight and targeting profiles. For the flight tuning itself see [Autopilot Profiles](Autopilot-Profiles); for target acquisition see [Targeting and Detection](Targeting-and-Detection); for the scripted event layer see [Triggers and Actions](Triggers-and-Actions). For the player-facing summary of how the fleet fights, see [Combat Behaviors](Combat-Behaviors).

## How a behavior is assembled

Each combat ship carries one `[RivalAI Behavior]` profile. That profile names a behavior **class** and then wires in the other subsystems:

- `AutopilotData` and `SecondaryAutopilotData`: the flight profiles for approach and for engaged combat.
- `TargetData` and `OverrideTargetData`: the target profiles for normal hunting and for being provoked.
- `TriggerGroups` and `Triggers`: the scripted events attached to the ship.
- A set of combat switches (static guns, turrets, barrage fire, ammo replenish) covered below.

The mod defines 233 behavior profiles.

## Behavior classes in use

Cali-NPC currently uses six behavior classes. Counts are how many of the 233 behaviors use each class.

| Class | Count | What it does |
|---|---|---|
| `HorseFighter` | 99 | Hybrid of Fighter and Horsefly. Flies to the target area on its (brawler) autopilot, then holds position while both fixed guns and turrets engage, strafing on cooldown. This is now the mod's dominant combat class after the 3.8.0 combat-feel restoration moved most fighters off `Hunter` and back onto active attack-run movement. |
| `Horsefly` | 45 | Turret-primary. Flies to the target area, then moves between random waypoints around the target while turrets fire. Does not use fixed guns. |
| `Hunter` | 39 | Advanced combat class, and the only one that uses a secondary autopilot. Approaches its despawn point on the primary autopilot when it has no target, and switches to the secondary autopilot to hold a firing band once it acquires one. In 3.8.0 the fleet was cut from roughly 100 Hunters to 39, restoring dynamic attack runs to the ships that had been parking at standoff. |
| `Passive` | 38 | No movement logic of its own. Used for cargo ships and stations that rely entirely on their triggers and actions for behavior. |
| `Strike` | 8 | Charge-and-break. Flies toward the target, charges directly in to fire fixed guns, then retreats a short distance and charges again. On planets the charge reads as a dive-bomb. Does not use vanilla autopilot. |
| `Fighter` | 4 | Small-grid fixed-gun craft. Approaches, then rotates to the target and strafes at close range. |

The Vulture class and its spiral autopilot are absent from the current payload. Chordata now uses HorseFighter; Mahi, standalone Stingray, and Lion Fish use Horsefly.

## Engagement triggers

Every combat behavior sets both of these (195 behaviors each):

- `EngageOnTargetLineOfSight: true` — the ship starts fighting when it gains line of sight to a valid target.
- `EngageOnWeaponActivation: true` — the ship starts fighting when its weapons come online against a target.

Together these mean a ship does not need to be shot first to open fire; seeing a valid target is enough.

## Weapon switches

Every behavior references one of three `[RivalAI Weapons]` profiles through `WeaponSystem`. Those profiles explicitly control turret use, static-gun use, barrage behavior, and ammo replenishment; the switches are centralized rather than repeated inline on every behavior. Spawn groups separately set `ReplenishSystems` for encounter-level block replenishment.

Weapon behavior still follows the class: turret-primary `Horsefly` ships lean on turrets, fixed-gun `Strike` and `Fighter` ships lean on forward guns, and `HorseFighter` ships use both.

## Class-specific tuning

- **HorseFighter timing:** `HorseFighterTimeEngaging` and `HorseFighterTimeApproaching` (48 behaviors each) set how long, in seconds, the ship holds its engage stance versus its approach stance before recalculating. In the mod these range roughly from 23 to 50 seconds engaging and 12 to 25 approaching, tuned per hull. These tags are read only by the `HorseFighter` class.
- **Strike tuning:** the eight `Strike` ships set `StrikeBeginSpaceAttackRunDistance`, `StrikeBeginPlanetAttackRunDistance`, `StrikeBreakawayDistance`, `StrikeOffsetRecalculationTime`, and the `StrikeEngageUseSafePlanetPathing` / `StrikeEngageUseCollisionEvasion` switches that govern the charge-and-break run.
- **Retreat:** three behaviors set `RetreatDespawnDistance`, the distance at which a retreating ship is allowed to despawn.

## Coordination hooks

- `RemoteControlCode` (39 behaviors) tags a ship into a shared command channel so lead ships and bosses can coordinate escorts and reinforcements. The boss encounters share a single code (`SI-Roaches-Boss-Any`) by design.
- `TriggerGroups` (1,047 references) and `Triggers` (692 references) attach the scripted event bundles that handle chatter, maydays, reinforcements, reputation, target sharing, the new "tell my dad" boss-call, and self-destruct. See [Triggers and Actions](Triggers-and-Actions).

## Verification

Class counts, tag counts, and value ranges are extracted directly from the mod's 233 `[RivalAI Behavior]` blocks. Class descriptions are quoted from the local Modular Encounters Systems wiki (`Core-Behavior.md`). Behavior is confirmed structurally against source and examples, not by live playtesting.
