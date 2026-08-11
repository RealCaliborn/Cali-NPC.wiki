[Home](Home)

# Targeting and Detection

This page explains how Cali-NPC V3 combat ships decide who to shoot: how they detect you, what actually makes you a valid target, how they pick one target out of several, and what does and does not hide you. For how ships fly once they have a target, see [Combat Behaviors](Combat-Behaviors) and [Autopilot Profiles](Autopilot-Profiles). For the ships' provoke and reinforcement logic, see [Triggers and Actions](Triggers-and-Actions).

## The short version

Most Cali-NPC ships will engage you if you are a powered, player-owned grid or character, at war with their faction, outside a safezone, and within about 10 km. That is the whole test for the great majority of the fleet. Radio silence does not help. Cutting power, staying in a safezone, or opening distance does.

## How an NPC acquires a target

Combat ships use RivalAI target profiles. A profile is a rule set the ship consults when it looks for something to fire on. Each combat ship runs two of them:

- A **primary profile**, set by `TargetData`, that governs normal target hunting.
- An **override profile**, set by `OverrideTargetData`, that takes over when the ship is provoked, for example when you damage it or a turret locks you. Once the override target is lost or the profile refreshes, the ship falls back to its primary profile.

The mod defines seven target profiles in total. Nearly the entire fleet shares one primary and one override; the rest are faction-specific variants.

## What makes you a valid target

Every profile evaluates candidates through three filter groups, and the RivalAI engine combines them like this:

- **MatchAll** filters: every one listed must be true.
- **MatchAny** filters: at least one listed must be true.
- **MatchNone** filters: none listed may be true.

For the common combat profile, the MatchAll set is:

- **Outside a safezone.** A target inside an active safezone is never selected.
- **Player-owned.** The grid or character must belong to a player.
- **Enemy relation.** You must be hostile to the ship's faction. Neutral standing keeps you off the list.
- **Powered.** A grid with no working power fails this check and is passed over.

Fail any one of these and the common ships will not engage, regardless of range.

## Broadcasting does not hide you

A widespread assumption is that running dark, with antennas and beacons off, keeps NPCs from finding you. In Cali-NPC V3 that is **not** true for the common profile.

The profile's MatchAny group is `Broadcasting`, `MovementScore`, and `LineOfSight`. Only one needs to be true. The `MovementScore` filter is listed with no `MinMovementScore` or `MaxMovementScore` set, and the RivalAI targeting code treats a thresholdless MovementScore filter as an automatic pass. Because one MatchAny hit is enough, the group is effectively always satisfied. The practical result: turning off antennas and beacons changes nothing about whether these ships target you.

For completeness, RivalAI's broadcast detection, when it is actually the deciding filter, reads the larger of your biggest broadcasting antenna radius and your biggest working beacon radius, and a `NonBroadcastVisualRange` gives a shorter fallback "eyeball" range for silent targets (6,000 to 9,000 m across the mod's profiles). A character on foot broadcasts at most 200 m. None of this gates the common fleet, because the always-true MovementScore filter sits beside it.

## Detection range and target selection

The common profile scans out to **10,000 m** and, from every valid candidate, selects the **nearest** (`GetTargetBy: ClosestDistance`). Consequences:

- Closing to point-blank pulls a ship's attention onto you and off a more distant ally, because nearest wins.
- Backing out past 10 km removes you from the scan and can cause the ship to drop you.

Targets are re-checked on a short cycle (`TimeUntilNextEvaluation`, default about two seconds). Between checks the ship keeps its current target; at each check it can drop a target that has left the radius, entered a safezone, or lost power, and reacquire the nearest remaining threat.

## Provoking a ship: the override

Shooting an NPC (among other events) switches it to its override profile. The common override, `TA-Common-Default-B`, drops the Broadcasting / MovementScore / LineOfSight group entirely and simply hunts the nearest valid target that is outside a safezone, player-owned, hostile, and powered. In effect, attacking a ship commits it to you directly. When it loses that target it reverts to the primary profile.

Because escorts can share targeting information, firing into the middle of a formation can commit the whole group. See [Triggers and Actions](Triggers-and-Actions) for the target-sharing and command mechanics behind this.

## Full profile reference

All values below are read directly from the mod's target profile definitions. "Refs" is how many behaviors reference the profile, out of 208 combat behaviors. Every profile requires the target to be **Powered** and **outside a safezone**; the per-profile detail lists only what each one adds.

| Profile | Role | Refs | Scan | Selection |
|---|---|---|---|---|
| `TA-Common-Default-A` | Primary | 135 | 10,000 m | Closest |
| `TA-Common-Default-B` | Override | 155 | 10,000 m | Closest |
| `TA-Common-8000-A` | Primary | 20 | 10,000 m | Closest |
| `TA-GKNT-NPC-Protection-A` | Primary | 13 | 10,000 m | Closest |
| `TA-GKNT-NPC-Protection-B` | Override | 13 | 12,000 m | Highest threat |
| `TA-PRTH-ECHO-Mayday-Player-A` | Primary | 2 | 10,000 m | Closest |
| `TA-PRTH-ECHO-Mayday-Player-B` | Override | 2 | 10,000 m | Closest |

Per-profile detail:

- **`TA-Common-Default-A`** — MatchAll: Owner (Player), Relation (Enemy). MatchAny: Broadcasting, MovementScore, LineOfSight. NonBroadcastVisualRange 7,000; MaxLineOfSight 10,000.
- **`TA-Common-Default-B`** — MatchAll: Owner (Player), Relation (Enemy). No MatchAny group; bare override with no signal gate.
- **`TA-Common-8000-A`** — MatchAll: Owner (Player), Relation (Enemy). MatchAny: Broadcasting, MovementScore, LineOfSight. NonBroadcastVisualRange 9,000; MaxLineOfSight 10,000.
- **`TA-GKNT-NPC-Protection-A`** — MatchAll: Owner (Player and NPC), Relation (Enemy). MatchAny: Broadcasting, MovementScore, LineOfSight. MatchNone: Faction. NonBroadcastVisualRange 6,000; MaxLineOfSight 8,000.
- **`TA-GKNT-NPC-Protection-B`** — MatchAll: Powered only. MatchNone: Faction. Selects by threat value rather than distance.
- **`TA-PRTH-ECHO-Mayday-Player-A`** — MatchAll: Owner (Player). MatchAny: Broadcasting, MovementScore, LineOfSight. NonBroadcastVisualRange 7,000; MaxLineOfSight 10,000.
- **`TA-PRTH-ECHO-Mayday-Player-B`** — MatchAll: Owner (Player). No MatchAny group; bare override.

The `TA-Common-8000-A` name refers to its intended engagement tier, not its scan radius; the actual `MaxDistance` in the file is 10,000 m.

## What actually helps you disengage

- **Break the 10 km radius.** Distance is the reliable lever; radio silence is not.
- **Enter a safezone.** A valid safezone drops you from selection.
- **Lose power, or stop being a valid target.** An unpowered, non-hostile, or non-player grid falls out of the list.

## Verification

The numbers and logic here are drawn from the mod's target profile `.sbc` files and the RivalAI framework source (`TargetingSystem.cs`, `TargetProfile.cs`). The always-satisfied MovementScore behavior is confirmed from the RivalAI parser code, not from live playtesting.
