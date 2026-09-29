[Home](Home)

# Targeting and Detection

This page describes the targeting configuration in the current payload. Target ranges match the **20,000 m long-range beacon or antenna** configured on NPC prefabs. The 1 m markers do not determine detection range. These are target-acquisition settings; weapons retain their own ranges, and ships retain their combat standoff distances. See [Combat Behaviors](Combat-Behaviors) and [Autopilot Profiles](Autopilot-Profiles) for movement after acquisition.

## Normal target acquisition

The common profiles require a target to be outside a safezone, player-owned, hostile to the NPC's faction, and powered. A powered hostile grid inside 20 km can therefore attract attention even with its antennas and beacons off. Faction-specific profiles have the exceptions listed below.

Combat behaviors select a primary profile through `TargetData` and an override through `OverrideTargetData`. Damage or shared targeting can supply an override target; its profile still governs whether that target is acceptable. Passive behaviors remain passive.

Target filters combine as follows:

- `MatchAll`: every listed condition must pass.
- `MatchAny`: at least one listed condition must pass.
- `MatchNone`: none of the listed conditions may pass.

The common primary profile's optional detection filters are Broadcasting, MovementScore and LineOfSight. Their configured distance limits are now 20 km.

## Running dark and the range boundary

The Broadcasting filter accepts a target whose own broadcast range exceeds its distance, or a target **strictly inside 20,000 m** through the visual fallback. Radio silence therefore does not hide an otherwise valid target inside this radius, even if it is stationary.

Movement is a separate possible detection hit. The profiles explicitly require a movement score of at least 200; it is not an automatic pass. The checked framework calculates this from linked-grid size and speed, with speeds below 1 m/s scoring zero. Its distance check is also strictly below 20,000 m.

Exactly at 20,000 m, proximity and movement do not pass. The maximum-distance test itself permits that boundary, but another applicable filter must admit the target. Beyond 20,000 m, these profiles reject it. A new acquisition skips the line-of-sight check in the checked framework, so visibility alone is not a reliable extra detection path at the boundary.

The limits match the prefabs' configured transmitters. Turning off or destroying an NPC antenna does not dynamically rewrite its target profile.

## Profile reference

All seven profiles have a 20,000 m maximum distance and require Powered and OutsideOfSafezone. The table lists their additional restrictions and selection rules. Counts include the isolated Hoplon barrage trial behavior.

| Profile | Role | Behavior references | Additional restrictions | Selection |
| --- | --- | ---: | --- | --- |
| `TA-Common-Default-A` | Primary | 152 | Player owner, Enemy relation, detection filter; prioritizes player-controlled grids | Highest target value |
| `TA-Common-Default-B` | Override | 180 | Player owner, Enemy relation | Closest |
| `TA-Common-8000-A` | Primary | 28 | Player owner, Enemy relation, detection filter | Closest |
| `TA-GKNT-NPC-Protection-A` | Primary | 13 | Player or NPC owner, Enemy relation, detection filter; excludes GKNT/ECHO | Closest |
| `TA-GKNT-NPC-Protection-B` | Override | 13 | Excludes GKNT/ECHO; no Owner or Relation filter | Highest target value |
| `TA-PRTH-ECHO-Mayday-Player-A` | Primary | 2 | Player owner, detection filter; no Relation filter | Closest |
| `TA-PRTH-ECHO-Mayday-Player-B` | Override | 2 | Player owner; no Relation filter | Closest |

Each primary detection filter group uses Broadcasting, MovementScore and LineOfSight with the same 20 km limits. The `TA-Common-8000-A` ID is retained for reference stability; its name does not describe its current scan radius.

## Losing a target

Leaving the radius, entering a safezone, losing power or failing another required filter can cause rejection during reevaluation. Neutral standing helps against the common Enemy-filter profiles, but is not universal protection against the specialized mayday/protection overrides.

Target rejection does not make a ship stop instantly. Hunter behaviors retain their last-known-target approach for the explicit 30-second lost-target timeout, and ships can reacquire targets or execute legitimate retreat/jump behavior. Escorts can receive targeting information from their formation; see [Triggers and Actions](Triggers-and-Actions).

## Verification

Profile values and the distance/filter rules above are checked against the payload and the available MES source. The profile values, filters, and reference counts above are extracted from the current payload. Static verification does not substitute for live navigation testing.
