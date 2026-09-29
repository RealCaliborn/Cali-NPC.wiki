[Home](Home)

# Defense Shields

Every faction's shielded ships use the same underlying shield system. This page explains how it actually works — capacity, recharge, heat, and the one mechanic that matters most in a fight: how a shield fails. For what each weapon does to a shield specifically, see the "vs Shields" column on the [Weapons](Weapons) page.

## Shield capacity isn't a fixed number

A shield's maximum charge isn't a stat carried by the emitter block — it's calculated from the ship itself, and it changes with the ship's condition. Three things drive it:

- **Total reactor and battery capacity.** Maximum shield strength scales with how much power the whole grid can produce — more installed reactor and battery capacity means a higher shield ceiling. (Recharge *speed* is a separate matter: it draws only on power that's spare at the moment, so a ship running its reactors hard for thrust and weapons recharges more slowly — but its maximum shield isn't reduced.)
- **How tightly the shield hugs the hull.** A larger shield bubble is less power-efficient than a tightly-fit one — the same power produces less effective HP the bigger the bubble gets.
- **How solidly built the hull is.** A hull densely packed with blocks gains more capacity than a hollow hull of the same overall dimensions.

Heat also cuts directly into maximum capacity — see below. Shield strength therefore depends on ship design, available power, and current heat, not just the installed emitter.

For **estimated** maximum shield capacity per ship, see [Estimated Shield HP](Shield-HP-Estimates) — computed from these rules and this server's settings, and flagged there as unconfirmed.

## Recharge, downtime, and full failure

A shield recharges from spare grid power once it stops taking damage, but not instantly or without limits:

- Recharge efficiency is capped well under 100% by default, and drops further the hotter the shield is running.
- If a shield takes enough damage in one spot to fully deplete on one of its six sides, that side goes offline and won't start recharging again for about **15 seconds**, even if the rest of the shield is fine.
- If the shield's total charge is driven all the way to zero, the whole shield fails and goes into a **45-second shutdown** before it can come back up at all — and even then, it returns pre-charged to only about a third of its maximum, not from empty.

Sustained, concentrated fire is what actually breaks a shield down — spreading damage thin lets it keep recovering.

## Heat

Taking damage generates heat; nothing else does. As heat builds, two separate things happen:

- **Recharge slows down** — the hotter the shield runs, the slower it recharges (down to around a fifth of its cold rate), and at maximum heat recharge **stops entirely** until the shield cools.
- **Maximum capacity itself shrinks**, the longer the shield stays hot — this is a real, standing penalty on top of the slower recharge, and it only recovers once the shield has gone undamaged for a while *and* is back to full charge.

Shields have an automatic emergency response to being run hot and low at the same time: they'll vent heat in a burst, accepting a deeper, standing cut to maximum capacity as the price of a temporary, much faster recharge. This kicks in on its own for NPC ships once heat gets high enough — it's the shield equivalent of an emergency dump, not something a player needs to trigger on them.

## How a shield actually fails mid-fight

Beyond simple depletion, shield condition creates an escalating chance for damage to bypass the health pool and strike the hull. Below roughly 60% of heat-adjusted charge, each hit rolls a bypass chance that starts at effectively 0% at the threshold and rises to roughly a **1-in-3 chance per hit** when the shield is fully drained and overheated.

This chance depends on shield condition rather than the attacking weapon, and applies to all incoming fire. It makes focus fire important: a lightly damaged shield does not leak damage this way, but one driven into the red does, independently of a weapon's own damage-vs-shields multiplier or bypass chance (see the [Weapons](Weapons) page).

## Equipment that changes the picture

- **Standard emitters** — the different emitter variants ships carry are functionally identical to each other for combat purposes; the differences between them are cosmetic or relate only to grid size. Bigger, better-looking, or NPC-specific emitters don't mean a stronger shield on their own.
- **Shield Enhancer** — provides a substantial upgrade, but its largest benefits—much faster recharge and better power efficiency—are limited to station-type shields, with a roughly 2.5x-to-3.5x recharge boost depending on shield management. On a mobile ship, it speeds recharge and slows heat build-up only while the shield is cool; the bonus disappears as heat rises.
- **Shield Modulator** — lets a shield trade resistance between kinetic and energy damage, up to a 3-to-1 ratio in either direction. It works only when automatic shield management is disabled; the default automatic setting overrides the trade-off and keeps the shield balanced. Most ships in this mod use automatic shields, so their Modulators do not adjust resistance.

## What this mod's ships actually carry

Most mobile cargo ships and haulers carry a single plain emitter with no Enhancer or Modulator — a working shield, but no special bonuses. A few notable exceptions:
- The mod's station-type structures (Poseidon's Wrath's Zenith Trade Hub and The Crown, Enclave's Mandir and Port Royal) carry the full Enhancer-and-Modulator combination, consistent with that combination being built around stationary defenses.
- One mobile ship, GIRR's Repurposed Passenger Transport, also carries the Enhancer-and-Modulator combination.
- GIRR's Modified Cargo Hauler carries two separate shield emitters — a working backup if the primary is destroyed.
- Poseidon's Wrath's Nymph is the only small-grid ship with a shield built into its prefab; other small-grid NPC ships can receive the injected spawn-time shield.

Two things can set an NPC ship's shield apart from a player's, and both come from the spawning system as it activates the shield on a mobile grid rather than from the shield blocks themselves: it needs no clear line of sight to open space to function, and it comes up **at full charge** the instant the ship spawns instead of having to build up from near-empty. A player-built shield gets neither — it charges from low and can be limited by line-of-sight. This is why an ambushing NPC ship hits the field already at full shield rather than vulnerable. Stations are the exception: their shield is part of the permanent saved build, and the spawn system can't apply this activation to a static grid — so a station's shield should not be assumed to come up instant-on and line-of-sight-free the way a mobile ship's does.

Most of this mod's shielded ships have their shield generator built directly into the prefab — including the Enhancer-and-Modulator fit on stations and a few ships. Where a grid isn't built with a shield, the spawn group's faction manipulation profile can add one at spawn (stations always carry theirs directly, as an injected shield can't be added to a static grid). See [Spawn Manipulations](Spawn-Manipulations) for the mechanism.

---

*Provenance: every mechanic and figure on this page — capacities, timers, heat behavior, recharge, and penetration math — is taken directly from the Defense Shields and Modular Encounters Systems source code, not from estimates or in-game observation. The one exception, flagged in the text above, is whether a station's built-in shield spawns already charged; that isn't determinable from the ship data and is left as an open question rather than stated as fact.*
