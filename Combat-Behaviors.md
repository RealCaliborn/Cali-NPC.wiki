[Home](Home)

# Combat Behaviors

NPC ships do not all fly the same way. Their hull, weapons, and assigned encounter role combine into a handful of recognizable patterns. The 3.8.0 combat-feel restoration shifted the balance of the fleet toward active movement: most ships that used to sit at standoff range were moved back onto close-in attack-run behavior, so encounters read as ships that close, weave, and make passes rather than parking in front of you. See the [Behavior Profiles](Behavior-Profiles) page for the class breakdown behind these patterns.

## Standoff gunships

Standoff ships try to preserve a firing band instead of orbiting at point-blank range. Common bands are **2,000–2,250 m** and **3,500–3,750 m**. Lampreys point fixed MACs into the fight at 3.5–3.75 km; Kraken, ThunderKraken, Leviathan, and Hoplon hold at 2–2.25 km, close enough that their whole battery — not just their longest-ranged guns — can actually fire. Closing the range does not switch off their turrets—it changes which parts of the battery can join in. A ship's chosen band is set by its **ship-targeting** weapons; its point-defense mounts (PDT, Discoball AMS, Tetra) don't factor into the band because they never fire on ships in the first place — a short-ranged point-defense turret does not pull a ship into a closer brawl.

## Brawlers

Brawlers close and keep pressure on the target. Chordata, Wraith, Scarab, many GIRR conversions, Golden Knight responders, and Poseidon's Wrath escorts use this family of movement. Some use an especially close form, including Sentinel-G, Sentinel-M, and Modified Hauler variants. Their advantage is overlapping turret arcs; their weakness is that damage to thrust or attitude control can spoil the attack geometry.

## Strafing fighters

Fighters make repeated attack passes rather than holding a capital-ship firing line. Saber and Swallow responders use speed and compact profiles; Nymph carries unusually long-ranged fixed railguns even though it flies as a fighter. A fighter that overshoots is repositioning, not necessarily leaving.

## Kiters and cargo ships

Cargo traffic follows its route and generally treats combat as an interruption. ECHO merchants call for protection when attacked or approached by a deeply hostile player. Other long-range combatants behave like kiters: they back away or reposition to rebuild their preferred band while continuing to fire guided weapons and turrets.

## Maneuvers and reactions

The 3.8.0 release added a layer of movement and reaction on top of the base patterns, so encounters vary instead of every ship flying the same line:

- **Attack runs, not standoffs.** Most combat ships now close in and make real attack runs rather than holding a fixed firing line at range. A ship weaving in and out is pressing an attack, not retreating.
- **Evasive flying.** Some ships barrel-roll and yaw hard while engaged, breaking up your aim instead of flying a predictable path.
- **Recovered attack patterns.** The Vulture spiral experiment was removed after ships could become trapped in unrecoverable movement. Chordata now makes HorseFighter attack runs; Mahi, standalone Stingray, and Lion Fish use Horsefly, with Mahi and Lion Fish holding the 2,000–2,250 m standoff profile.
- **Wounded-ship escalation.** When some hulls drop to low hull, they switch into a more aggressive attack posture for the rest of the fight, replacing the old boss "enrage" mechanic (which was removed — bosses are now aggressive from the opening).
- **Wider ramming.** Ramming is no longer a BASS-only trick; a few other factions' hulls will also charge in and try to ram, and any ship stripped of its weapons may ram as a last resort.
- **"Tell my dad."** A handful of weak low-tier ships (some GIRR, PRTH, and VOID hulls) have a small chance, when attacked, to taunt you and call in their faction's full top-tier boss encounter — reinforcements and all. See [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters#tell-my-dad-boss-call).

## Target selection

Combat ships acquire valid hostile player grids and characters, with weapon activation and line of sight able to begin an engagement. Turrets choose targets according to their own capabilities; large artillery, point defense, and fixed guns therefore contribute differently. In particular, dedicated point-defense mounts (the PDT Point Defense Turret, Discoball Laser AMS, and Tetra Interior Defense Laser) are configured to engage only incoming missiles, meteors, or boarders — they never fire on your ship, so they add nothing to a hull's anti-ship output regardless of their raw stats. Escorts can inherit the lead ship's attacker, so firing on the center of a formation may cause the entire group to commit. For the full detection and target-acquisition rules — including why running dark does not hide you — see [Targeting and Detection](Targeting-and-Detection).

## Retreat, jump, and coordination

Some encounter roles have jump-away or timed departure logic; merchant support and mayday responders may arrive or leave by jump. A ship opening distance is not always retreating—it may be restoring its firing band. Lead ships can call additional grids, and escorts share targeting information. ECHO calls can produce Golden Knight fighters; heavy Poseidon's Wrath and GIRR encounters can add combatants; Kraken coordinates nearby Stingbaby fighters. See [Spawning and Despawn](Spawning-and-Despawn) for persistence rules.

## Disabled ships

When a ship is knocked out of action — its control core destroyed, disabled, or cut off from power — it now goes still instead of flailing. Its gyros and thrusters cut out and its inertial dampeners switch on, so a dead hull settles in place rather than spinning at full speed or coasting off into deep space. This covers nearly every ship in the mod, from swarm fighters and cargo haulers to capital hulls; only a couple of single-purpose devices (such as GIRR's probe traps, which have their own scripted end) are excepted.

A few of the heaviest combatants may instead detonate when disabled, taking their reactor and any warheads with them rather than leaving a pristine wreck. Most hulls simply stop and drift to rest, leaving a salvageable husk.

This disabled-ship layer is self-contained and can be switched off mod-wide from a single value in the mod's files, in case a server ever encounters the rare Modular Encounters Systems crash tied to ships being destroyed. It is on by default.
