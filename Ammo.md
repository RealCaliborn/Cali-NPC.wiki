[Home](Home)

# Ammo

This page covers what the ammunition types named on the [Weapons](Weapons) page actually mean in practice. For how ranges, fire rates, and multi-ammo weapons work at the framework level, see [WeaponCore](WeaponCore).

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

## Falloff

A few weapon families — most notably the railgun family and the Discoball Laser AMS — lose damage the farther their shot travels, down to a fraction of their close-range output by the time they reach maximum range. This is noted directly on the [Weapons](Weapons) page for any weapon it applies to. Most weapons hold their full listed damage across their entire range.

## Damage type

Every round is fundamentally either kinetic or energy in nature, which matters most for how it interacts with a shield — see [Defense Shields](Defense-Shields) and the "vs Shields" column on the [Weapons](Weapons) page for the practical effect of that distinction on each weapon.

## Grid size

By default, a small-grid weapon hitting a large-grid target takes an additional penalty beyond its listed damage unless its ammunition explicitly compensates for the size difference — small ships genuinely punch below their raw numbers against capital hulls, on top of anything else working against them. A few weapons (Heavy Bolter, Paladin Cannon, Nova Strike) switch grid-size and armor scaling off entirely, dealing their full listed damage regardless of target size or armor class — see [WeaponCore](WeaponCore).
