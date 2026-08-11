[Home](Home)

# WeaponCore

Every turret, cannon, railgun, missile launcher, and beam in this mod uses WeaponCore. This page explains its shared mechanics so the figures on the [Weapons](Weapons) page make sense in context. For what individual ammo types (AP, HE, guided, shrapnel, and so on) actually mean, see [Ammo](Ammo).

## Range: two different numbers, and only one wins

A weapon's real maximum range comes from one of two places, and they don't always agree:

- **The mount's own engagement cap.** Many turrets and cannons have an explicit AI engagement limit set on the mount itself. When this is set, it's authoritative — it can be considerably shorter than the physical distance the ammunition could otherwise travel. A shell that could fly ten kilometers might still be capped at five, because that's as far as the turret is allowed to aim.
- **The ammunition's own travel distance.** When a weapon has no such cap, its real range falls back to how far its shot physically travels before expiring. Beam weapons almost always work this way — their range comes purely from the beam's own reach.

The [Weapons](Weapons) page always lists the one that actually applies — a beam's from its own reach, a hardpoint-capped weapon's from its mount cap where one is set and otherwise from ammunition travel.

Some weapons also have a **minimum** engagement range — a dead zone where they refuse to fire at all if the target is too close. This is called out directly on any weapon that has one.

## Nominal vs. Sustained DPS

A weapon's raw fire rate—its damage rate without interruptions—rarely matches its output in a real fight. Most weapons have some kind of throttle:

- **Heat.** Firing generates heat; once a weapon runs hot, it has to slow down or stop until it cools. A weapon like this hits hard in a short opening burst and noticeably less hard afterward.
- **Burst-and-reload cycles.** Some weapons fire a fixed number of rounds in quick succession, then have a mandatory pause before the next burst. Averaged over that whole cycle, the real damage rate is much lower than the burst-only number suggests.

The [Weapons](Weapons) page shows both: **Nominal DPS** is the uncapped rate, and **Sustained DPS** is the real long-run average after accounting for throttling. A weapon with only one figure listed has no such throttle — its number is already the real, sustained rate.

## Hitscan beams vs. travelling shots

Every weapon in the mod fires one of two fundamentally different kinds of shot, and it changes how the weapon behaves in a fight:

- **Hitscan beams.** A beam weapon (`Beams.Enable=true` in its WeaponCore ammo) has no projectile at all. Each tick it resolves as an instantaneous ray from the muzzle to its aim point, so it lands the instant it fires at any distance inside its range, cannot be dodged by a manoeuvring target, and offers point defense nothing to intercept mid-flight. Its range is the beam's own reach rather than a mount cap. Every laser and ion mount in the mod is hitscan — they are grouped together under [Beams](Weapons#beams) on the Weapons page.
- **Travelling shots.** Everything else — ballistic shells, railgun and MAC slugs, energy *bolts* (blasters and pulse batteries), and guided missiles/torpedoes — launches a projectile with a real flight time. It can miss a moving target, arrives later at longer range, and (for anything with hit points) can be shot down in flight. A fast railgun or MAC slug still travels; "very fast" is not the same as hitscan. The [Weapons](Weapons#projectile-speed) page lists each travelling weapon's actual projectile speed.

One caveat when reading the raw definitions: a handful of **ballistic and railgun rounds carry a beam-flagged *fragment*** (the shrapnel or sub-munition a shell spawns when it detonates), and the MAC family's "High Power" mode is likewise a fragment-delivery round. Those beam flags sit on the *secondary* payload, not on the weapon's primary shot, so the weapon itself is still a travelling-shot weapon — it is not hitscan. Only a weapon whose *primary, independently-fired* round is a beam counts, which is exactly the [Beams](Weapons#beams) list. See the next section for how the primary round is told apart from its fragments.

## One weapon, several ammo types

Many weapons don't fire a single fixed round — they draw from a pool of several ammo definitions. Two very different things can be going on when that happens, and telling them apart matters:

- **A genuine selectable round.** Some weapons can choose between meaningfully different ammunition — an armor-piercing shell versus a high-explosive one, for example — as their actual primary fire.
- **An impact-triggered fragment or sub-munition.** Many "extra" ammo entries attached to a weapon are never fired on their own at all. They're spawned automatically when the primary round hits something — a shrapnel burst, a follow-up detonation stage, a proximity-triggered secondary charge. These contribute to a weapon's total damage but aren't a separate choice a player or the AI makes.

WeaponCore data distinguishes the two, but a round must also not be reachable only as another round's fragment to count as independently fireable. This determination therefore combines two flags rather than relying on names. When independently fireable rounds differ meaningfully in range, damage, or shield behavior, the [Weapons](Weapons) page lists those differences instead of a misleading average.

A round can have its own shield multiplier or bypass value yet contribute almost no damage if its triggered secondary payload delivers the actual damage. The Mark IV and Series 8 MAC's "High Power" mode and the 500mm Gun Turret's Casaba round both work this way — see their notes on the [Weapons](Weapons) page.

## Damage scaling

Beyond raw damage, several independent multipliers decide how much integrity a shot actually removes from the block it lands on:

- **Grid size and armor type.** Most ammunition scales its damage by the target's grid size (small-grid weapons usually hit large-grid targets for less) and by armor class (light armor, heavy armor, or non-armor). A few weapons opt out entirely — Heavy Bolter, Paladin Cannon, and Nova Strike deal their base damage to every block class and grid size alike, so the usual armor-class and small-grid rules don't apply to them.
- **Weapon-block hardening.** WeaponCore makes weapon blocks themselves far tougher than ordinary blocks: it overrides each mounted weapon's own damage multiplier at the start of a session, so most weapon blocks take only a fraction of normal damage (commonly a quarter — four times as durable). This is why grinding down a turret takes longer than its size suggests, and it overrides whatever the block's own definition claimed. The per-weapon values and the exceptions — the Ion Cannon takes full damage; the ordnance launchers are only lightly hardened — are laid out in the block-defense table on the [Weapons](Weapons) page.
- **Shields.** Damage to a shield is scaled separately again, by a per-round shield multiplier. This is significant enough to have its own page: see [Defense Shields](Defense-Shields) for how shields work, and the "vs Shields" column on the [Weapons](Weapons) page for what each weapon does to one.

These multipliers stack, so a shot's real effect depends on what it hits as much as on its listed damage.

## Range falloff

A few weapon families lose damage with distance, dropping toward a fraction of their close-range damage at maximum range. The affected weapons are identified directly; most maintain full damage throughout their range.
