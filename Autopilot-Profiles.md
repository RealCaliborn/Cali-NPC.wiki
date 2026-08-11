[Home](Home)

# Autopilot Profiles

This page documents the RivalAI **autopilot** layer that flies every Cali-NPC V3 ship: the nine flight profiles the mod defines, how the primary and secondary profiles split "get to the fight" from "hold the firing band," and the exact engage, disengage, speed, and strafe values each profile uses. For the classes that choose these profiles see [Behavior Profiles](Behavior-Profiles); for the player-facing description of the resulting flight patterns see [Combat Behaviors](Combat-Behaviors).

## Primary versus secondary

Each combat behavior references two autopilot profiles:

- **Primary** (`AutopilotData`): how the ship travels to and approaches the target area when it is not yet holding a firing band.
- **Secondary** (`SecondaryAutopilotData`): how the ship flies once it is engaged, including the engage and disengage band it tries to hold.

Almost the whole fleet shares one primary profile and swaps the secondary to set its combat range. That single choice of secondary profile is what makes one hull a close brawler and another a long-range standoff gunship.

## The engage and disengage band

Two values define a ship's preferred combat range in the secondary profile:

- `EngageDistanceSpace` / `EngageDistancePlanet`: the distance at which the ship switches from approaching into its engage stance (rotate to target and strafe).
- `DisengageDistanceSpace` / `DisengageDistancePlanet`: the distance at which the ship considers itself too far and resumes approaching.

A ship works to sit between these two numbers. A wider gap makes a looser band; a low pair makes a brawler that stays in your face.

## Profile roster

Values are read directly from the mod's autopilot definitions. Space and planet values are identical in every mod profile, so a single figure is shown. "Refs" combines primary and secondary references.

| Profile | Typical use | Refs | Engage (m) | Disengage (m) | Ideal max speed | Strafe min target dist |
|---|---|---|---|---|---|---|
| `AP-Common-Default-A` | Primary approach / travel for nearly all ships | 161 | n/a | n/a | 160 | 1,500 |
| `AP-Common-Strike-Default-A` | Primary for Strike charge craft | 6 | n/a (offset charge) | n/a | 360 | offset 1,200 to 2,000 |
| `AP-Common-Brawler-Close-B` | Secondary, in-your-face brawlers | 28 | 400 | 700 | 400 | 150 |
| `AP-Common-Brawler-Default-B` | Secondary, standard brawlers | 43 (+3 primary) | 900 | 1,000 | 400 | 400 |
| `AP-Common-Standoff-1500-2000-B` | Secondary, tight standoff | 10 | 1,750 | 2,000 | 400 | 1,500 |
| `AP-Common-Standoff-1500-2250-B` | Secondary, common standoff | 69 | 2,000 | 2,250 | 400 | 1,500 |
| `AP-Common-Standoff-2500-3750-B` | Secondary, mid standoff | 9 | 3,500 | 3,750 | 400 | 2,500 |
| `AP-Common-Standoff-3500-4750-B` | Secondary, long standoff | 2 | 4,500 | 4,750 | 400 | 3,500 |
| `AP-GKNT-NPC-Protection` | Golden Knight protection responders | GKNT | 500 | 2,000 | 400 | 150 |

`AP-Common-Default-A` and `AP-Common-Strike-Default-A` are travel and charge profiles, so they do not define a hold-position engage band; their combat geometry comes from the behavior class or from an offset charge rather than from engage and disengage distances.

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

Every value here is extracted directly from the mod's nine `[RivalAI Autopilot]` blocks. Tag meanings are quoted from the local Modular Encounters Systems wiki (`Autopilot.md`). Flight behavior is confirmed structurally, not by live playtesting.
