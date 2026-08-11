[Home](Home)

# Triggers and Actions

This page documents the RivalAI **trigger, action, and command** layer that makes Cali-NPC V3 ships do more than fly and shoot: the chatter, distress calls, reinforcement jumps, reputation shifts, target sharing, ramming, and self-destruct that give each faction its character. For the ships that carry these events see [Behavior Profiles](Behavior-Profiles); for the encounters they build see [Station Maydays](Station-Maydays) and [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters).

## How the event system is structured

The layer has four building blocks:

- **Trigger** (`[RivalAI Trigger]`, 530 in the mod): a watcher that fires when a condition is met, for example a timer elapsing or a player coming near.
- **Action** (`[RivalAI Action]`, 655 in the mod): what happens when a trigger fires, for example sending chatter or spawning reinforcements.
- **TriggerGroup** (`[RivalAI TriggerGroup]`, 108 in the mod): a named bundle of triggers, attached to a behavior in one line.
- **Command / Code**: broadcast strings that let one ship's action fire another ship's trigger, which is how coordination works across a formation.

A trigger names one or more actions with `[Actions:...]`, and a behavior pulls in triggers directly with `[Triggers:...]` or in bundles with `[TriggerGroups:...]`.

## Trigger types in use

A trigger's `[Type:...]` decides what it watches. Counts are occurrences across the mod.

| Type | Count | Fires when |
|---|---|---|
| `Timer` | 201 | A cooldown elapses. The backbone of repeating chatter and staged sequences. |
| `PlayerNear` | 85 | A player comes within `TargetDistance`. Drives maydays and proximity events. |
| `CommandReceived` | 83 | The ship hears a matching command code from another NPC. The coordination listener. |
| `Damage` | 71 | The ship takes damage, optionally filtered by damage type. Drives provoke and retaliation. |
| `Manual` | 28 | Fired explicitly by another action rather than by a world condition. |
| `AcquiredTarget` | 18 | The ship gains a target it did not have before. |
| `NoWeapon` | 14 | All of the ship's weapons become unable to fire. |
| `Compromised` | 11 | The ship's remote control block stops working, that is, the ship is disabled. |
| `TurretTarget` | 7 | A turret locks a target. |
| `LostTarget` | 5 | The ship loses its target without acquiring a new one. |
| `TargetNear` / `PlayerFar` / `Session` / `JumpCompleted` / `HasTarget` | 1 to 2 each | Situational hooks used by specific encounters. |

Triggers also carry timing and gating: `StartsReady`, `MinCooldownMs` / `MaxCooldownMs` for a randomized recharge, `MaxActions` to cap how many times a trigger may fire, and `MinPlayerReputation` / `MaxPlayerReputation` to gate events on the player's standing with the faction. `ExcludedDamageTypes` and `DamageTypes` narrow what a `Damage` trigger reacts to.

## What actions do

Actions are the verbs. The most common ones in the mod, by occurrence:

| Action area | Tags | Effect |
|---|---|---|
| Chatter | `UseChatBroadcast`, `ChatData` (350+ each) | The faction voice lines and warnings you see in antenna range. |
| Reinforcement and spawning | `Spawner`, `SpawnEncounter` (220+ each), `BroadcastCommandProfiles` (97) | Calls in additional ships, escorts, and mayday responders. |
| Trigger control | `EnableTriggers`, `DisableTriggers`, `ResetCooldownTimeOfTriggers`, `ManuallyActivateTrigger` | Sequences events by arming, disarming, and resetting other triggers. This is how staged encounters advance. |
| Reputation | `ChangeReputationWithPlayers`, `ChangeAttackerReputation` (with radius, faction, and amount) | Shifts your standing with the faction based on what you do. |
| Target control | `SwitchToReceivedTarget`, `ChangeTargetProfile` / `NewTargetProfileId`, `RefreshTarget`, `BroadcastDamagerTarget` | Shares and switches targets, including handing an attacker to escorts. |
| Movement and speed | `ChangeAutopilotSpeed` / `NewAutopilotSpeed`, `Ramming`, `BarrelRoll`, `StopAllRotation`, `StopAllThrust`, `ChangeInertiaDampeners` | One-off flight overrides, including the ramming doctrine on certain hulls. |
| Jump | `JumpToTarget`, `JumpToJumpedEntity`, `JumpToWaypoint` | Warp arrivals and departures for maydays and responders. |
| Destruction | `SelfDestruct`, `GenerateExplosion` (with range and damage), `StaggerWarheadDetonation`, `ForceDespawn` | The detonate-on-disable behavior of the heaviest hulls and clean despawns elsewhere. |
| Chance | `Chance` (22) | Makes an action fire only some of the time, for variety. |

## Coordination through commands

The command system is what turns a formation into a coordinated group:

- A ship's action broadcasts with `BroadcastCommandProfiles` (97 uses), sending a code out to a radius.
- Other ships listen with a `CommandReceived` trigger tuned to `CommandReceiveCode` (83 uses).
- On hearing a matching code, the listener runs its own actions: sharing a target with `SwitchToReceivedTarget`, spawning an escort, or advancing a mayday stage.

This is why firing on the center of a formation can commit the whole group, and why one lead ship can call reinforcements the rest of the fleet responds to. Boss encounters share a single command channel by design.

## Reputation as a gate

Many events are gated on your standing. Triggers use `MinPlayerReputation` and `MaxPlayerReputation` so that, for example, a merchant only calls for protection against a player who is already deeply hostile, and actions use `ChangeReputationWithPlayers` and `ChangeAttackerReputation` to move your standing as a consequence of your actions. Two factions are deliberately kept out of loot and reputation rewards as a design rule; see [Loot and Salvage](Loot-and-Salvage).

## Verification

Trigger, action, and group counts and the type distribution are extracted directly from the mod's `[RivalAI Trigger]`, `[RivalAI Action]`, and `[RivalAI TriggerGroup]` blocks. Type and tag meanings are quoted from the local Modular Encounters Systems wiki and confirmed against the RivalAI source where the wiki is silent. Behavior is confirmed structurally, not by live playtesting.
