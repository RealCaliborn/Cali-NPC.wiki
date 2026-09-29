[Home](Home)

# Triggers and Actions

This page documents the RivalAI **trigger, action, and command** layer that makes Cali-NPC V3 ships do more than fly and shoot: the chatter, distress calls, reinforcement jumps, reputation shifts, target sharing, ramming, and self-destruct that give each faction its character. For the ships that carry these events see [Behavior Profiles](Behavior-Profiles); for the encounters they build see [Station Maydays](Station-Maydays) and [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters).

## How the event system is structured

The layer has four building blocks:

- **Trigger** (`[RivalAI Trigger]`, 541 in the mod): a watcher that fires when a condition is met, for example a timer elapsing or a player coming near.
- **Action** (`[RivalAI Action]`, 669 in the mod): what happens when a trigger fires, for example sending chatter or spawning reinforcements.
- **TriggerGroup** (`[RivalAI TriggerGroup]`, 115 in the mod): a named bundle of triggers, attached to a behavior in one line.
- **Command / Code**: broadcast strings that let one ship's action fire another ship's trigger, which is how coordination works across a formation.

A trigger names one or more actions with `[Actions:...]`, and a behavior pulls in triggers directly with `[Triggers:...]` or in bundles with `[TriggerGroups:...]`.

## Trigger types in use

A trigger's `[Type:...]` decides what it watches. Counts are occurrences across the mod.

| Type | Count | Fires when |
|---|---|---|
| `Timer` | 205 | A cooldown elapses. The backbone of repeating chatter and staged sequences. |
| `CommandReceived` | 87 | The ship hears a matching command code from another NPC. The coordination listener. |
| `PlayerNear` | 81 | A player comes within `TargetDistance`. Drives maydays and proximity events. |
| `Damage` | 78 | The ship takes damage, optionally filtered by damage type. Drives provoke, retaliation, and the "tell my dad" boss-call. |
| `Manual` | 28 | Fired explicitly by another action rather than by a world condition. |
| `AcquiredTarget` | 20 | The ship gains a target it did not have before. |
| `NoWeapon` | 14 | All of the ship's weapons become unable to fire. |
| `Compromised` | 11 | The ship's remote control block stops working, that is, the ship is disabled. |
| `TurretTarget` | 7 | A turret locks a target. |
| `LostTarget` | 5 | The ship loses its target without acquiring a new one. |
| `PlayerFar` / `Session` / `JumpCompleted` / `HasTarget` | 1 to 2 each | Situational hooks used by specific encounters. |

Triggers also carry timing and gating: `StartsReady`, `MinCooldownMs` / `MaxCooldownMs` for a randomized recharge, `MaxActions` to cap how many times a trigger may fire, and `MinPlayerReputation` / `MaxPlayerReputation` to gate events on the player's standing with the faction. `ExcludedDamageTypes` and `DamageTypes` narrow what a `Damage` trigger reacts to.

When a trigger authors a cooldown explicitly, Cali-NPC pairs the minimum and
maximum endpoints. RivalAI defaults to 0–1 ms and resolves an authored minimum
above a missing/default maximum by lowering the minimum, so a half-authored range
does not preserve the apparent delay. The static graph gate rejects partial,
negative, nonnumeric, or inverted explicit trigger ranges.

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
| Chance | `Chance` (346) | Makes an action fire only some of the time. Used heavily since 3.8.0 to vary chatter and reactions, and to gate the rare "tell my dad" boss-call. |

## Coordination through commands

The command system is what turns a formation into a coordinated group:

- A ship's action broadcasts with `BroadcastCommandProfiles` (101 uses), sending a code out to a radius.
- Other ships listen with a `CommandReceived` trigger tuned to `CommandReceiveCode` (87 uses).
- On hearing a matching code, the listener runs its own actions: sharing a target with `SwitchToReceivedTarget`, spawning an escort, or advancing a mayday stage.

This is why firing on the center of a formation can commit the whole group, and why one lead ship can call reinforcements the rest of the fleet responds to. Boss encounters share a single command channel by design.

## The "tell my dad" boss-call

Added in 3.8.0, a small set of weak low-tier ships (GIRR, PRTH, and VOID hulls) carry a `TG-<faction>-Tattle` trigger group. When one of them is attacked, a `Damage` trigger rolls a `[Chance:10]` (~10%) check; on success the ship taunts you over chat and spawns its faction's real top-tier boss encounter — with full reinforcements and no boss-spacing gate. The `[Chance:10]` value is the tuning knob for how often this happens. See [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters#tell-my-dad-boss-call).

The 3.8.0 low-hull **escalation** reaction lives here too, as a shared combat condition/trigger (`CD-Common-LowHull-35` / the common combat-reaction group): when a hull drops to low health it can switch into a more aggressive subclass for the rest of the fight. This replaced the removed boss "enrage" mechanic.

## Reputation as a gate

Many events are gated on your standing. Triggers use `MinPlayerReputation` and `MaxPlayerReputation` so that, for example, a merchant only calls for protection against a player who is already deeply hostile, and actions use `ChangeReputationWithPlayers` and `ChangeAttackerReputation` to move your standing as a consequence of your actions. Two factions are deliberately kept out of loot and reputation rewards as a design rule; see [Loot and Salvage](Loot-and-Salvage).

## Verification

Trigger, action, and group counts and the type distribution are extracted directly from the mod's `[RivalAI Trigger]`, `[RivalAI Action]`, and `[RivalAI TriggerGroup]` blocks. Type and tag meanings are quoted from the local Modular Encounters Systems wiki and confirmed against the RivalAI source where the wiki is silent. Behavior is confirmed structurally, not by live playtesting.
