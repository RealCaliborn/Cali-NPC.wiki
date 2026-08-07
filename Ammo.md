[Home](Home)

# Ammo

This page explains the ammunition types listed on the [Weapons](Weapons) page. For how ranges, fire rates, and multi-ammo weapons work at the framework level, see [WeaponCore](WeaponCore).

## Common ammunition types

- **AP (armor-piercing)** — built to punch through armor efficiently; usually the more reliable, steady-damage choice on a weapon that offers it alongside other rounds.
- **HE (high-explosive)** — trades some armor penetration for a wider damage footprint, often including its own shrapnel or fragmentation effect on impact.
- **Guided** — steers toward its target rather than flying a straight line, at some cost to raw impact damage. Point defense and hard maneuvering are the real counters, not just distance.
- **Flak / shrapnel** — short-lived, close-range fragmentation, usually secondary to a weapon's main round rather than its primary damage source.
- **Energy beam** — instant, hitscan damage with no travel time and nothing for point defense to intercept, at the cost of range and, on some weapons, a heat throttle.
- **Nuclear / warhead-class** — represented by a small number of exceptionally rare rounds (the Casaba round on the 500mm Gun Turret, Shiva Missile Pods) that deal area damage far beyond a normal shot and, in the Casaba round's specific case, bypass shields entirely through their sub-munition chain.

## Primary rounds vs. impact effects

A weapon's "Damage / ammunition" description on the Weapons page describes its real, independently-fired round. Many of those rounds also trigger a secondary effect automatically on impact — a shrapnel burst, a follow-up detonation — that isn't a separate choice, just a consequence of the primary round landing. Those impact effects are already folded into the weapon's listed damage rather than presented as extra ammo choices; see [WeaponCore](WeaponCore) for how primary rounds and impact effects are told apart.

A smaller number of weapons automatically cycle through more than one round as part of their own normal firing sequence — a mix of tracer, armor-piercing, and high-explosive shots fired in a repeating pattern, for example, rather than a single unchanging round. This is a real part of how those weapons fire, distinct from an impact effect, and is reflected in their listed damage as an average across the cycle.

## Shooting down ordnance

Guided ordnance is not guaranteed to reach you. Missiles, torpedoes, deployed drones, and even the heavier explosive gun shells carry hit points, so **point-defense weapons can destroy them in flight** before they detonate. This cuts both ways: an enemy formation's point-defense screen (PDT Point Defense Turrets, Discoball Laser AMS, and the dual-role autocannons/CIWS) will shoot down *your* torpedoes and missiles, and your own point defense will thin out theirs.

How survivable a piece of ordnance is depends on its hit points:

- **Trivially intercepted (1–3 HP):** M-2 Destroyer missiles (1), M-8 Destroyer missiles (3), Archer and Swarmer sub-missiles (1–2). A single point-defense mount clears these reliably.
- **Need focused fire (10–40 HP):** M-1 Torpedoes (26), Shiva nuclear torpedoes (30), Moray mines (10), and the heavy HE/cluster shells from the 300–500 mm guns (10–18).
- **Very tough (300 HP):** the Guardian AI drone — sustained point defense will eventually kill one, but a single mount will not.

Energy beams (all the lasers and ion beams) are hitscan and have nothing to intercept — point defense does nothing against them. A beam-heavy attacker is therefore harder to screen against than a missile boat, and your own beams punch through an enemy point-defense screen that would eat your torpedoes.

## Falloff

A few weapon families — most notably the railgun family and the Discoball Laser AMS — lose damage the farther their shot travels, down to a fraction of their close-range output by the time they reach maximum range. This is noted directly on the [Weapons](Weapons) page for any weapon it applies to. Most weapons hold their full listed damage across their entire range.

## Damage type

Every round is either kinetic or energy, a distinction that matters most against shields. See [Defense Shields](Defense-Shields) and the "vs Shields" column on the [Weapons](Weapons) page for each weapon's practical effect.

## Grid size

By default, a small-grid weapon suffers an additional damage penalty against a large-grid target unless its ammunition explicitly compensates for the size difference. Small ships therefore underperform their raw numbers against capital hulls. A few weapons (Heavy Bolter, Paladin Cannon, Nova Strike) switch grid-size and armor scaling off entirely, dealing their full listed damage regardless of target size or armor class — see [WeaponCore](WeaponCore).
