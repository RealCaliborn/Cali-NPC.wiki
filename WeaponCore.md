[Home](Home)

# WeaponCore

Every weapon in this mod — every turret, cannon, railgun, missile launcher, and beam — runs on the same underlying combat framework, WeaponCore. This page explains the mechanics that framework applies across the board, so the per-weapon figures on the [Weapons](Weapons) page make sense in context. For what individual ammo types (AP, HE, guided, shrapnel, and so on) actually mean, see [Ammo](Ammo).

## Range: two different numbers, and only one wins

A weapon's real maximum range comes from one of two places, and they don't always agree:

- **The mount's own engagement cap.** Many turrets and cannons have an explicit AI engagement limit set on the mount itself. When this is set, it's authoritative — it can be considerably shorter than the physical distance the ammunition could otherwise travel. A shell that could fly ten kilometers might still be capped at five, because that's as far as the turret is allowed to aim.
- **The ammunition's own travel distance.** When a weapon has no such cap, its real range falls back to how far its shot physically travels before expiring. Beam weapons almost always work this way — their range comes purely from the beam's own reach.

The [Weapons](Weapons) page always lists the one that actually applies. A beam's range comes from one source, while a hardpoint-capped weapon requires both the mount cap and ammunition travel distance to determine its effective maximum.

Some weapons also have a **minimum** engagement range — a dead zone where they refuse to fire at all if the target is too close. This is called out directly on any weapon that has one.

## Nominal vs. Sustained DPS

A weapon's raw fire rate — how fast it would deal damage if it could fire forever without stopping — is rarely what it actually delivers in a real fight. Most weapons have some kind of throttle:

- **Heat.** Firing generates heat; once a weapon runs hot, it has to slow down or stop until it cools. A weapon like this hits hard in a short opening burst and noticeably less hard afterward.
- **Burst-and-reload cycles.** Some weapons fire a fixed number of rounds in quick succession, then have a mandatory pause before the next burst. Averaged over that whole cycle, the real damage rate is much lower than the burst-only number suggests.

The [Weapons](Weapons) page shows both: **Nominal DPS** is the uncapped rate, and **Sustained DPS** is the honest long-run average once the throttle is accounted for. A weapon with only one figure listed has no such throttle — its number is already the real, sustained rate.

## One weapon, several ammo types

Many weapons don't fire a single fixed round — they draw from a pool of several ammo definitions. Two very different things can be going on when that happens, and telling them apart matters:

- **A genuine selectable round.** Some weapons can choose between meaningfully different ammunition — an armor-piercing shell versus a high-explosive one, for example — as their actual primary fire.
- **An impact-triggered fragment or sub-munition.** Many "extra" ammo entries attached to a weapon are never fired on their own at all. They're spawned automatically when the primary round hits something — a shrapnel burst, a follow-up detonation stage, a proximity-triggered secondary charge. These contribute to a weapon's total damage but aren't a separate choice a player or the AI makes.

The framework's own data marks every ammo type as one or the other, which is what makes it possible to tell a weapon's real primary loadout apart from its impact effects rather than guessing from naming alone — though a round also has to avoid being reached only as another round's fragment for it to actually count as independently fireable, so this is a combination of two flags rather than a single switch. Where a weapon's real, independently-fireable rounds differ meaningfully from each other (in range, damage, or shield behavior), the [Weapons](Weapons) page notes that explicitly rather than collapsing them into one misleading average.

One consequence worth flagging directly: a round can carry a shield multiplier or bypass value on its own definition while contributing almost none of a weapon's actual damage, if the real damage is delivered by a secondary payload it triggers rather than by the round itself. The Mark IV and Series 8 MAC's "High Power" mode and the 500mm Gun Turret's Casaba round both work this way — see their notes on the [Weapons](Weapons) page.

## Damage scaling

Beyond raw damage, several independent multipliers decide how much integrity a shot actually removes from the block it lands on:

- **Grid size and armor type.** Most ammunition scales its damage by the target's grid size (small-grid weapons usually hit large-grid targets for less) and by armor class (light armor, heavy armor, or non-armor). A few weapons opt out entirely — Heavy Bolter, Paladin Cannon, and Nova Strike deal their base damage to every block class and grid size alike, so the usual armor-class and small-grid rules don't apply to them.
- **Weapon-block hardening.** WeaponCore makes weapon blocks themselves far tougher than ordinary blocks: it overrides each mounted weapon's own damage multiplier at the start of a session, so most weapon blocks take only a fraction of normal damage (commonly a quarter — four times as durable). This is why grinding down a turret takes longer than its size suggests, and it overrides whatever the block's own definition claimed. The per-weapon values and the exceptions — the Ion Cannon takes full damage; the ordnance launchers are only lightly hardened — are laid out in the block-defense table on the [Weapons](Weapons) page.
- **Shields.** Damage to a shield is scaled separately again, by a per-round shield multiplier. This is significant enough to have its own page: see [Defense Shields](Defense-Shields) for how shields work, and the "vs Shields" column on the [Weapons](Weapons) page for what each weapon does to one.

These multipliers stack, so a shot's real effect depends on what it hits as much as on its listed damage.

## Range falloff

A handful of weapon families lose damage the farther their shot has to travel, dropping toward a fraction of their close-range damage by the time they reach maximum range. This is called out directly on any weapon where it applies — most weapons hold their full damage across their entire range and have no such penalty.
