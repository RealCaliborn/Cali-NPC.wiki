[Home](Home)

# Autopilot Profiles

This page documents the RivalAI **autopilot** layer that flies every Cali-NPC V3 ship: the ten flight profiles the mod defines, how a ship's primary and (for Hunters) secondary profiles set its travel and combat range, and the exact engage, disengage, speed, and strafe values each profile uses. For the classes that choose these profiles see [Behavior Profiles](Behavior-Profiles); for the player-facing description of the resulting flight patterns see [Combat Behaviors](Combat-Behaviors).

## Primary versus secondary

RivalAI gives each combat behavior two autopilot slots, but **how many of them a ship uses depends on its behavior class**:

- **Primary** (`AutopilotData`): the profile a ship always flies. For most of the fleet it is also the profile that sets combat range.
- **Secondary** (`SecondaryAutopilotData`): an alternate profile a ship switches to once it has a target. **Only the `Hunter` class reads this slot.** `HorseFighter`, `Horsefly`, and `Fighter` never switch autopilots, so for those classes the primary profile is the whole story.

This gives two ways a hull arrives at its combat range:

- A **Hunter** keeps `AP-Common-Default-A` as its travel primary and picks a Standoff or Brawler **secondary** to set the band it holds once it acquires a target. The 39 Hunter ships are exactly the 39 behaviors that define a secondary profile. (This was around 100 before 3.8.0; the combat-feel restoration moved most of them to `HorseFighter`, which flies its combat profile as its primary.)
- A **HorseFighter, Horsefly, Fighter, or Vulture** sets its range through its **primary**: it is assigned a Brawler or spiral profile directly and flies it from approach through the whole fight. These classes are close-range attackers by construction.

## The engage and disengage band

Two values define a ship's preferred combat range — read from its **secondary** profile for a Hunter, or from its **primary** profile for a Brawler-class ship:

- `EngageDistanceSpace` / `EngageDistancePlanet`: the distance at which the ship switches from approaching into its engage stance (rotate to target and strafe).
- `DisengageDistanceSpace` / `DisengageDistancePlanet`: the distance at which the ship considers itself too far and resumes approaching.

A ship works to sit between these two numbers. A wider gap makes a looser band; a low pair makes a brawler that stays in your face.

## Profile roster

Values are read directly from the mod's autopilot definitions. Space and planet values are identical in every mod profile, so a single figure is shown. "Refs" combines primary and secondary references.

| Profile | Typical use | Refs | Engage (m) | Disengage (m) | Ideal max speed | Strafe min target dist |
|---|---|---|---|---|---|---|
| `AP-Common-Standoff-1500-2250-B` | Hunter secondary, common standoff | 70 | 2,000 | 2,250 | 400 | 1,500 |
| `AP-Common-Brawler-Default-B` | Standard brawlers | 62 | 900 | 1,000 | 400 | 400 |
| `AP-Common-Default-A` | Primary travel for every Hunter | 39 | n/a | n/a | 160 | 1,500 |
| `AP-Common-Brawler-Close-B` | In-your-face brawlers | 30 | 400 | 700 | 400 | 150 |
| `AP-Common-Standoff-1500-2000-B` | Hunter secondary, tight standoff | 10 | 1,750 | 2,000 | 400 | 1,500 |
| `AP-Common-Standoff-2500-3750-B` | Hunter secondary, mid standoff | 9 | 3,500 | 3,750 | 400 | 2,500 |
| `AP-Common-Strike-Default-A` | Primary for Strike charge craft | 8 | n/a (offset charge) | n/a | 360 | offset 1,200 to 2,000 |
| `AP-Common-Vulture-Spiral-B` | Vulture spiral attackers (added 3.8.0) | 3 | 1,200 | 2,000 | 400 | — |
| `AP-Common-Standoff-3500-4750-B` | Hunter secondary, long standoff | 2 | 4,500 | 4,750 | 400 | 3,500 |
| `AP-GKNT-NPC-Protection` | Golden Knight protection responders | GKNT | 500 | 2,000 | 400 | 150 |

`AP-Common-Default-A` and `AP-Common-Strike-Default-A` are travel and charge profiles, so they do not define a hold-position engage band; their combat geometry comes from the behavior class or from an offset charge rather than from engage and disengage distances. `AP-Common-Vulture-Spiral-B` is the new spiral profile: it holds a loose 1,200–2,000 m band while the `Vulture` class circles the target rather than sitting still.

## Shared flight tuning

Across the combat profiles the mod keeps these consistent:

- `RotationMultiplier: 1.25` on every profile, a uniform turn-rate scaling.
- `UseProjectileLeadPrediction: true` everywhere, so ships lead their shots against moving targets.
- `IdealMaxSpeed: 400` on the combat secondaries (the travel primary is capped lower at 160), with `IdealMinSpeed` of 10 to 20.
- `MaxSpeedTolerance: 5` on most profiles, the allowed drift from ideal speed before correction.

## Strafing

Every combat profile sets `AllowStrafing: true`. The strafe feel is tuned per profile through:

- `StrafeMinDurationMs` / `StrafeMaxDurationMs`: how long a strafe lasts. Brawlers and standoffs run longer strafes (up to 6,000 ms); the travel primary uses short 1,000 to 1,500 ms nudges.
- `StrafeMinCooldownMs` / `StrafeMaxCooldownMs`: the gap between strafes, generally 2,000 to 5,000 ms.
- `StrafeMinimumTargetDistance`: how close the ship must be before it will strafe toward the target, which scales with the profile's band (150 m for close brawlers up to 3,500 m for long standoff).
- `StrafeMinimumSafeAngleFromTarget`, `StrafeSpeedCutOff`, and `StrafeDistanceCutOff`: guardrails that suppress strafing when the geometry or speed would put the ship at risk.

## The Strike exception

`AP-Common-Strike-Default-A` does not hold a band at all. It disables `SlowDownOnWaypointApproach`, sets an offset of 1,200 to 2,000 m from the target, and enables `UseVelocityCollisionEvasion` with tight `AngleAllowedForForwardThrust` and `MaxVelocityAngleForSpeedControl` values of 15 degrees. This produces the charge, break, and re-charge run of the Strike behavior rather than a stationary firing line.

## Verification

Every value here is extracted directly from the mod's ten `[RivalAI Autopilot]` blocks. Tag meanings are quoted from the local Modular Encounters Systems wiki (`Autopilot.md`). Flight behavior is confirmed structurally, not by live playtesting.
