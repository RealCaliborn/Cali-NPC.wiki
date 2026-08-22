[Home](Home)

# Combat Behaviors

NPC ships do not all fly the same way. Their hull, weapons, and assigned encounter role combine into four recognizable patterns.

## Standoff gunships

Standoff ships try to preserve a firing band instead of orbiting at point-blank range. Common bands are **2,000–2,250 m** and **3,500–3,750 m**. Lampreys point fixed MACs into the fight at 3.5–3.75 km; Kraken, ThunderKraken, Leviathan, and Hoplon hold at 2–2.25 km, close enough that their whole battery — not just their longest-ranged guns — can actually fire. Closing the range does not switch off their turrets—it changes which parts of the battery can join in. A ship's chosen band is set by its **ship-targeting** weapons; its point-defense mounts (PDT, Discoball AMS, Tetra) don't factor into the band because they never fire on ships in the first place — a short-ranged point-defense turret does not pull a ship into a closer brawl.

## Brawlers

Brawlers close and keep pressure on the target. Chordata, Wraith, Scarab, many GIRR conversions, Golden Knight responders, and Poseidon's Wrath escorts use this family of movement. Some use an especially close form, including Sentinel-G, Sentinel-M, and Modified Hauler variants. Their advantage is overlapping turret arcs; their weakness is that damage to thrust or attitude control can spoil the attack geometry.

## Strafing fighters

Fighters make repeated attack passes rather than holding a capital-ship firing line. Saber and Swallow responders use speed and compact profiles; Nymph carries unusually long-ranged fixed railguns even though it flies as a fighter. A fighter that overshoots is repositioning, not necessarily leaving.

## Kiters and cargo ships

Cargo traffic follows its route and generally treats combat as an interruption. ECHO merchants call for protection when attacked or approached by a deeply hostile player. Other long-range combatants behave like kiters: they back away or reposition to rebuild their preferred band while continuing to fire guided weapons and turrets.

## Target selection

Combat ships acquire valid hostile player grids and characters, with weapon activation and line of sight able to begin an engagement. Turrets choose targets according to their own capabilities; large artillery, point defense, and fixed guns therefore contribute differently. In particular, dedicated point-defense mounts (the PDT Point Defense Turret, Discoball Laser AMS, and Tetra Interior Defense Laser) are configured to engage only incoming missiles, meteors, or boarders — they never fire on your ship, so they add nothing to a hull's anti-ship output regardless of their raw stats. Escorts can inherit the lead ship's attacker, so firing on the center of a formation may cause the entire group to commit. For the full detection and target-acquisition rules — including why running dark does not hide you — see [Targeting and Detection](Targeting-and-Detection).

## Retreat, jump, and coordination

Some encounter roles have jump-away or timed departure logic; merchant support and mayday responders may arrive or leave by jump. A ship opening distance is not always retreating—it may be restoring its firing band. Lead ships can call additional grids, and escorts share targeting information. ECHO calls can produce Golden Knight fighters; heavy Poseidon's Wrath and GIRR encounters can add combatants; Kraken coordinates nearby Stingbaby fighters. See [Spawning and Despawn](Spawning-and-Despawn) for persistence rules.

## Disabled ships

When a ship is knocked out of action — its control core destroyed, disabled, or cut off from power — it now goes still instead of flailing. Its gyros and thrusters cut out and its inertial dampeners switch on, so a dead hull settles in place rather than spinning at full speed or coasting off into deep space. This covers nearly every ship in the mod, from swarm fighters and cargo haulers to capital hulls; only a couple of single-purpose devices (such as GIRR's probe traps, which have their own scripted end) are excepted.

A few of the heaviest combatants may instead detonate when disabled, taking their reactor and any warheads with them rather than leaving a pristine wreck. Most hulls simply stop and drift to rest, leaving a salvageable husk.

This disabled-ship layer is self-contained and can be switched off mod-wide from a single value in the mod's files, in case a server ever encounters the rare Modular Encounters Systems crash tied to ships being destroyed. It is on by default.
