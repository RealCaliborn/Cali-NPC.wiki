[Home](Home)

# Behavior Profiles

This page documents the RivalAI **behavior** layer that drives every combat ship in Cali-NPC V3: which behavior classes the mod uses, how many ships use each, and the behavior-level settings that decide whether a ship uses fixed guns or turrets, how it replenishes ammo, and how it links to its flight and targeting profiles. For the flight tuning itself see [Autopilot Profiles](Autopilot-Profiles); for target acquisition see [Targeting and Detection](Targeting-and-Detection); for the scripted event layer see [Triggers and Actions](Triggers-and-Actions). For the player-facing summary of how the fleet fights, see [Combat Behaviors](Combat-Behaviors).

## How a behavior is assembled

Each combat ship carries one `[RivalAI Behavior]` profile. That profile names a behavior **class** and then wires in the other subsystems:

- `AutopilotData` and `SecondaryAutopilotData`: the flight profiles for approach and for engaged combat.
- `TargetData` and `OverrideTargetData`: the target profiles for normal hunting and for being provoked.
- `TriggerGroups` and `Triggers`: the scripted events attached to the ship.
- A set of combat switches (static guns, turrets, barrage fire, ammo replenish) covered below.

The mod defines 208 combat behavior profiles.

## Behavior classes in use

RivalAI offers ten behavior classes. Cali-NPC uses six of them. Counts are how many of the 208 behaviors use each class.

| Class | Count | What it does |
|---|---|---|
| `HorseFighter` | 89 | Hybrid of Fighter and Horsefly. Flies to the target area, then holds position while both fixed guns and turrets engage, strafing on cooldown. The mod's workhorse combat class. |
| `Horsefly` | 39 | Turret-primary. Flies to the target area, then moves between random waypoints around the target while turrets fire. Does not use fixed guns. |
| `Passive` | 38 | No movement logic of its own. Used for cargo ships and stations that rely entirely on their triggers and actions for behavior. |
| `Hunter` | 33 | Advanced combat class. Approaches its despawn point on the primary autopilot when it has no target, and switches to the secondary autopilot to hold a firing band once it acquires one. |
| `Strike` | 6 | Charge-and-break. Flies toward the target, charges directly in to fire fixed guns, then retreats a short distance and charges again. On planets the charge reads as a dive-bomb. Does not use vanilla autopilot. |
| `Fighter` | 3 | Small-grid fixed-gun craft. Approaches, then rotates to the target and strafes at close range. |

The two remaining combat-capable classes (`CargoShip`, `Escort`, `Patrol`, `Nautical`, `Scout`, `Sniper`) are not used by this mod's combat set.

## Engagement triggers

Every combat behavior sets both of these (170 behaviors each):

- `EngageOnTargetLineOfSight: true` — the ship starts fighting when it gains line of sight to a valid target.
- `EngageOnWeaponActivation: true` — the ship starts fighting when its weapons come online against a target.

Together these mean a ship does not need to be shot first to open fire; seeing a valid target is enough.

## Weapon switches

These behavior-level flags decide how a ship uses its guns:

| Tag | Uses | Meaning in this mod |
|---|---|---|
| `UseTurrets` | 148 | Ship's turrets are allowed to track and fire. |
| `UseStaticGuns` | 111 | Ship's forward-fixed weapons are allowed to fire. |
| `MaxStaticWeaponRange` | 111 | Range cap for fixed guns. Set to `-1` (no cap, use weapon range) on 94 behaviors; the rest cap at 2,500, 4,000, or 9,000 m. |
| `UseBarrageFire` | 152 | Salvo-style fire. Set to `false` on nearly all of them; a small number enable it. |
| `UseAmmoReplenish` | 102 | The ship's WeaponCore and vanilla ammo is refilled so it does not run dry. Prefabs shipped without loaded ammo still fight because of this. |

Turret-primary `Horsefly` ships leave `UseStaticGuns` off; fixed-gun `Strike` and `Fighter` ships lean on it. `HorseFighter` ships typically enable both.

## Class-specific tuning

- **HorseFighter timing:** `HorseFighterTimeEngaging` and `HorseFighterTimeApproaching` (89 behaviors each) set how long, in seconds, the ship holds its engage stance versus its approach stance before recalculating. In the mod these range roughly from 23 to 62 seconds engaging and 12 to 34 approaching, tuned per hull.
- **Strike tuning:** the six `Strike` ships set `StrikeBeginSpaceAttackRunDistance`, `StrikeBeginPlanetAttackRunDistance`, `StrikeBreakawayDistance`, `StrikeOffsetRecalculationTime`, and the `StrikeEngageUseSafePlanetPathing` / `StrikeEngageUseCollisionEvasion` switches that govern the charge-and-break run.
- **Retreat:** three behaviors set `RetreatDespawnDistance`, the distance at which a retreating ship is allowed to despawn.

## Coordination hooks

- `RemoteControlCode` (39 behaviors) tags a ship into a shared command channel so lead ships and bosses can coordinate escorts and reinforcements. The boss encounters share a single code (`SI-Roaches-Boss-Any`) by design.
- `TriggerGroups` (836 references) and `Triggers` (255) attach the scripted event bundles that handle chatter, maydays, reinforcements, reputation, target sharing, and self-destruct. See [Triggers and Actions](Triggers-and-Actions).

## Verification

Class counts, tag counts, and value ranges are extracted directly from the mod's 208 `[RivalAI Behavior]` blocks. Class descriptions are quoted from the local Modular Encounters Systems wiki (`Core-Behavior.md`). Behavior is confirmed structurally against source and examples, not by live playtesting.
