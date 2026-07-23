[Home](Home)

# Defense Shields

Every faction's shielded ships use the same underlying shield system. This page explains how it actually works — capacity, recharge, heat, and the one mechanic that matters most in a fight: how a shield fails. For what each weapon does to a shield specifically, see the "vs Shields" column on the [Weapons](Weapons) page.

## Shield capacity isn't a fixed number

A shield's maximum charge isn't a stat carried by the emitter block — it's calculated from the ship itself, and it changes with the ship's condition. Three things drive it:

- **Spare reactor and battery power.** A shield draws on whatever power the grid isn't using for anything else. A ship running its reactors near capacity for thrust and weapons has less shield capacity available than one with power to spare.
- **How tightly the shield hugs the hull.** A larger shield bubble is less power-efficient than a tightly-fit one — the same power produces less effective HP the bigger the bubble gets.
- **How solidly built the hull is.** A hull that's densely packed with blocks relative to its overall size gets a real capacity bonus over a hull with a lot of empty space inside its silhouette; this rewards a heavily-built ship over a hollow one of the same overall dimensions.

Heat also cuts directly into maximum capacity — see below. In practice, this means shield strength isn't just "which emitter is installed" — it moves with the ship's power state and current heat, in addition to a real difference between ship designs.

## Recharge, downtime, and full failure

A shield recharges from spare grid power once it stops taking damage, but not instantly or without limits:

- Recharge efficiency is capped well under 100% by default, and drops further the hotter the shield is running.
- If a shield takes enough damage in one spot to fully deplete on one of its six sides, that side goes offline and won't start recharging again for about **15 seconds**, even if the rest of the shield is fine.
- If the shield's total charge is driven all the way to zero, the whole shield fails and goes into a **45-second shutdown** before it can come back up at all — and even then, it returns pre-charged to only about a third of its maximum, not from empty.

Sustained, concentrated fire is what actually breaks a shield down — spreading damage thin lets it keep recovering.

## Heat

Taking damage generates heat; nothing else does. As heat builds, two separate things happen:

- **Recharge slows down** — at maximum heat, a shield can recharge up to **six times slower** than when cold.
- **Maximum capacity itself shrinks**, the longer the shield stays hot — this is a real, standing penalty on top of the slower recharge, and it only recovers once the shield has gone undamaged for a while *and* is back to full charge.

Shields have an automatic emergency response to being run hot and low at the same time: they'll vent heat in a burst, trading away some of that standing capacity penalty for a temporary, much faster recharge. This kicks in on its own for NPC ships once heat gets high enough — it's the shield equivalent of an emergency dump, not something a player needs to trigger on them.

## How a shield actually fails mid-fight

Beyond simple depletion, a shield's condition creates a real, escalating chance for damage to skip its health pool entirely and hit the hull directly. Once a shield drops below roughly 60% of its heat-adjusted charge, every further hit rolls a chance to fully bypass it — starting at effectively 0% right at that threshold and climbing to roughly a **1-in-3 chance per hit** once the shield is fully drained and overheated. This is a property of the shield's own condition, not the attacking weapon, and it applies regardless of what's firing — with one known exception: the Guardian AI Launcher's deployed drones are specifically built to resist slipping through this way.

This is the real reason focus fire matters as much as it does: a shield that's only lightly damaged gets none of this benefit, but one driven into the red starts leaking damage through on its own, independent of whatever a weapon's own damage-vs-shields multiplier or bypass chance already does (see the [Weapons](Weapons) page).

## Equipment that changes the picture

- **Standard emitters** — the different emitter variants ships carry are functionally identical to each other for combat purposes; the differences between them are cosmetic or relate only to grid size. Bigger, better-looking, or NPC-specific emitters don't mean a stronger shield on their own.
- **Shield Enhancer** — a real, substantial upgrade, but its biggest bonus (far faster recharge and much better power efficiency) is reserved for station-type shields — a roughly 2.5x-to-3.5x recharge boost depending on how the shield is being managed. On a mobile ship it still helps — faster recharge and a much slower heat build-up — but only while the shield is running cool; that bonus fades out entirely as heat climbs.
- **Shield Modulator** — lets a shield trade resistance between kinetic and energy damage, up to a 3-to-1 ratio in either direction. This only has any effect at all when the shield's automatic management is turned off — under the default automatic setting, the Modulator's trade-off is overridden and the shield stays balanced regardless of how it's set. Most of this mod's ships run automatic shields, so the Modulator is present on a few hulls but isn't actually adjusting anything on them.

## What this mod's ships actually carry

Most mobile cargo ships and haulers carry a single plain emitter with no Enhancer or Modulator — a working shield, but no special bonuses. A few notable exceptions:
- The mod's station-type structures (Poseidon's Wrath's Zenith Trade Hub and The Crown, Enclave's Mandir and Port Royal) carry the full Enhancer-and-Modulator combination, consistent with that combination being built around stationary defenses.
- One mobile ship, GIRR's Repurposed Passenger Transport, also carries the Enhancer-and-Modulator combination.
- GIRR's Modified Cargo Hauler carries two separate shield emitters — a working backup if the primary is destroyed.
- Poseidon's Wrath's Nymph is the only small-grid ship in the fleet that carries a shield at all.

Every ship's shield generator works without needing a clear line of sight to open space, unlike a player-built shield — this is handled by the spawning system itself rather than being a property of the shield blocks.
