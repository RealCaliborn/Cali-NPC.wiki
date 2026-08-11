[Home](Home)

# Targeting and Detection

This page explains how Cali-NPC V3 combat ships decide who to shoot: how they detect you, what actually makes you a valid target, how they pick one target out of several, and what does and does not hide you. For how ships fly once they have a target, see [Combat Behaviors](Combat-Behaviors).

## The short version

Most Cali-NPC ships will engage you if you are a powered, player-owned grid or character, at war with their faction, outside a safezone, and within roughly 10 km. That is the whole test for the great majority of the fleet. Radio silence does not help. Cutting power, staying in a safezone, or opening distance does.

## How an NPC acquires a target

Combat ships use RivalAI target profiles. A profile is a rule set the ship consults when it looks for something to fire on. Each combat ship runs two of them:

- A **primary profile** that governs normal target hunting.
- An **override profile** that takes over when the ship is provoked, for example when you damage it or it is handed a target by a command. Once the override target is lost, the ship falls back to its primary profile.

Nearly the entire fleet shares one primary profile and one override. A small number of special roles (Golden Knight protection responders, some Poseidon's Wrath station defenders) use their own variants, noted below.

## What makes you a valid target

For the common profile, a candidate must meet **all** of these at once:

- **Outside a safezone.** A target inside an active safezone is never selected.
- **Player-owned.** The grid or character must belong to a player. Unowned debris and NPC-owned grids are ignored by this check.
- **Enemy relation.** You must be at war with, or otherwise hostile to, the ship's faction. Neutral standing keeps you off the list.
- **Powered.** A grid with no working power fails this check and is passed over. A fully depowered ship reads as inert.

If you fail any one of these, the common combat ships will not engage, no matter how close you are.

## Broadcasting does not hide you

A widespread assumption is that running dark, with antennas and beacons switched off, keeps NPCs from finding you. In Cali-NPC V3 that is **not** true for the common combat profile.

The profile is willing to accept a target that is broadcasting **or** that registers movement **or** that is in line of sight. Only one of those needs to be true. The movement condition is configured with no threshold, so in practice it is always satisfied. Because one of the three is enough, the whole group is effectively always met. The result is that turning off your antennas and beacons changes nothing about whether these ships will target you. A character on foot broadcasts at most 200 m from a suit, but even that does not matter here, because broadcasting is not what gates detection.

Broadcasting still matters for the game at large (turrets, other mods, and being seen on the HUD), but it is not the lever that hides you from Cali-NPC's main fleet.

## Detection range and how a target is chosen

The common profile scans out to **10 km (10000 m)** and, from every valid candidate, selects the **nearest** one. Practical consequences:

- Closing to point-blank range tends to pull a ship's attention onto you and off a more distant ally, because nearest wins.
- Backing out past 10 km removes you from the scan and can cause the ship to drop you.

Targets are re-checked on a short cycle, roughly every two seconds. Between checks the ship keeps its current target; at each check it can drop a target that has left the radius, entered a safezone, or lost power, and reacquire the nearest remaining threat.

## Provoking a ship: the override

Shooting an NPC (among other events) can switch it to its override profile. The override drops the broadcasting, movement, and line-of-sight group entirely and simply hunts the nearest valid target that is outside a safezone, player-owned, hostile, and powered. In effect, attacking a ship commits it to you directly. If it loses that target, it reverts to its primary profile and resumes normal hunting.

Because escorts can share targeting information, firing into the middle of a formation can commit the whole group. See [Combat Behaviors](Combat-Behaviors) for how formations and escorts coordinate.

## Faction and role variations

- **Golden Knight protection responders** use a wider override that reaches out to **12 km (12000 m)** and picks by **highest threat value** rather than nearest. These ships prioritize the most dangerous target in range, not simply the closest one.
- A handful of **Poseidon's Wrath station mayday** defenders use their own tuned profiles with the same core requirements described above.

## What actually helps you disengage

- **Break the 10 km radius.** Distance is the reliable lever; radio silence is not.
- **Enter a safezone.** A valid safezone drops you from selection.
- **Lose power, or stop being a valid target.** An unpowered, or non-hostile, or non-player grid falls out of the target list.

## Under the hood

For readers cross-referencing the mod files: the shared primary profile is `TA-Common-Default-A` (used by 135 behaviors) with `TA-Common-Default-B` as its override (referenced 155 times), out of 208 behavior profiles. The variants named above are `TA-GKNT-NPC-Protection-B` (12 km, highest threat value) and the `TA-PRTH-ECHO-Mayday-Player` pair. The always-satisfied movement condition is the `MovementScore` filter carrying no `MinMovementScore` or `MaxMovementScore`, which the RivalAI targeting code treats as an automatic pass; since it shares a "match any" group with `Broadcasting` and `LineOfSight`, that group is always met. These values are drawn from the mod's target profile definitions and the RivalAI framework source, not from live playtesting.
