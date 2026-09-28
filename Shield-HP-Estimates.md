[Home](Home)

# Estimated Shield HP

This page lists an **estimated** maximum shield capacity for every shielded mobile NPC ship in the fleet. For how shields actually behave — recharge, heat, downtime, and how they fail mid-fight — see [Defense Shields](Defense-Shields). For how much shield strength translates into survivability against a given weapon, cross-reference the "vs Shields" column on [Weapons](Weapons).

> ⚠️ **These numbers are estimates, and are not yet confirmed against the live game.** They are calculated directly from the Defense Shields formula in the mod's source code, applied to each ship's power output and hull dimensions under this server's settings. They have **not** been read out of a running server or verified in play. Treat them as a relative guide — which ships are tougher than which, and roughly by how much — rather than exact figures. Real values may differ, especially at the extremes.

## What the numbers are based on — this server's settings

A shield's maximum capacity is not a fixed stat; it's computed from the ship and scaled by a handful of server-wide settings. This server runs **non-default** Defense Shields settings, so shield strength here is not the same as on a stock install. The values that differ:

| Setting | This server | Stock default | Effect on shield HP |
|---|---|--:|---|
| `BaseScaler` | **150** | 175 | Master multiplier on every shield's capacity. At 150 it's **0.857×** the stock baseline — shields here are about **14% weaker** than a default install for the same ship. |
| `PowerScaler` | **8** | 1 | Controls the "power density" limiter. On stock, packing a lot of power into a small hull is penalized (less shield per MW). At 8 that penalty is effectively **switched off** for normal ships, so high-output tiered reactors deliver their **full** contribution to shield strength. This is why these ships hit hard on shields despite compact reactor rooms. |
| `SizeScaler` | 7.5 | 7.5 | Unchanged from stock — shield-bubble size scaling is default. |

Everything else (grid-size ratios, hull-density scaling, heat behavior) is at stock defaults.

**Net effect:** the lower `BaseScaler` pulls every number down ~14% versus a stock server, while the raised `PowerScaler` means the fleet's tiered reactors (Common → Exotic tech) count at full value instead of being throttled. The two roughly offset for power-dense warships; lightly-powered hulls feel only the `BaseScaler` reduction.

## How each ship's number is built

For each ship the estimate multiplies three things:

1. **Total grid power** — the combined maximum output of every reactor, hydrogen engine, and battery on the hull. Shield capacity scales directly with this, and it's the dominant factor. NPC ships use the lower tiered tech power blocks — **Common (2×), Rare (4×), and Exotic (8×)** only, not the higher Prosonic (16×) or Tellurium (32×) tiers — but even an 8× reactor contributes over a thousand MW.
2. **A size factor** — larger, boxier hulls spread the same power over a bigger shield bubble and get less capacity per MW. Long or lanky ships (note the high size-scaler on the *Trident* and *Thunderbolt*) pay for it here, while small tight hulls get more capacity per MW.
3. **A power-mix factor** — ships built on tiered reactors get the full baseline; a hull that also carries a lot of stock vanilla batteries or generators is weighted slightly differently. Ships marked **†** carry some vanilla nerf-listed power blocks (usually batteries) and are adjusted accordingly.

Shields on mobile ships come up **instantly at full charge** when the ship spawns (see [Defense Shields](Defense-Shields)), so these figures represent the capacity a ship actually presents the moment it arrives — not a value it has to charge up to.

## These are in the same league as player shields

NPC shield HP here reaches the **tens of millions**, which is the same scale a player build hits — because it's the *same formula*. A shield's capacity is driven mainly by installed reactor and battery power, and the fleet's warships carry a lot of it (MRC07 alone runs ~28,000 MW of installed reactor/battery power). A player who stacks a **Shield Enhancer + Fortify + a tight sphere-fit on a small dedicated hull** can push *beyond* these numbers — those are real extra multipliers — but the baseline plain-emitter shield an NPC carries is already in this range at equal power. So a big NPC warship is genuinely a tens-of-millions-HP shield target, not a soft one. Ships marked **‡** additionally carry an Enhancer, which (with Fortify, and while near-stationary) can lift them further still — their figure is a floor.

---

## Estimated shield HP by faction

*Sorted strongest-first within each faction. † = carries some vanilla (non-tiered) nerf-listed power blocks. ‡ = carries a Shield Enhancer — real capacity is well above this figure (the enhancer/fortify multiplier is not modelled); shown as a `≥` floor.*

### VOID

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Thunder_Kraken | Large | 48,128 | 90×52×140 | 6.29 | **114,736,134** |
| Kraken † | Large | 22,416 | 90×55×142 | 6.30 | **48,285,535** |
| Leviathan † | Large | 19,140 | 88×52×130 | 6.19 | **42,433,929** |
| Lion Fish | Large | 14,928 | 88×62×125 | 6.11 | **36,633,340** |
| Lamprey B | Large | 7,260 | 28×22×92 | 5.13 | **21,227,689** |
| Lamprey † | Large | 6,288 | 28×22×110 | 5.57 | **16,814,701** |
| Horror | Large | 5,280 | 92×90×90 | 5.97 | **13,260,379** |
| Chordata † | Large | 5,136 | 32×28×110 | 6.13 | **11,925,081** |
| Mahi † | Large | 2,820 | 20×20×65 | 3.86 | **10,566,702** |
| Stingray † | Large | 4,359 | 52×30×88 | 6.35 | **9,390,773** |
| Wraith | Large | 3,264 | 68×68×60 | 5.69 | **8,602,980** |
| Hunter † | Large | 1,272 | 28×25×42 | 3.73 | **4,885,078** |
| Stingbaby | Small | 93 | 8×5×10 | 0.91 | **1,545,788** |
| Urchin B † | Large | 396 | 20×40×32 | 3.64 | **1,494,932** |
| Urchin S † | Large | 396 | 20×40×32 | 3.64 | **1,494,932** |
| StingBro | Small | 88 | 15×4×6 | 0.96 | **1,383,564** |

### GKNT

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Patrol Gunboat D | Large | 10,272 | 38×40×110 | 6.25 | **24,646,310** |
| The Sword of Justice | Large | 8,664 | 98×62×82 | 5.88 | **22,119,413** |
| Patrol Gunboat B | Large | 5,952 | 32×48×88 | 6.28 | **14,210,153** |
| Patrol Gunboat A | Large | 5,952 | 32×45×90 | 6.32 | **14,122,549** |
| Patrol Gunboat C | Large | 5,952 | 32×45×90 | 6.32 | **14,122,549** |
| Saber Heavy Fighter | Small | 78 | 10×4×13 | 1.06 | **1,107,461** |
| Swallow Light Fighter | Small | 36 | 8×4×10 | 0.86 | **626,389** |

### GIRR

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Captured Cruiser | Large | 25,440 | 62×40×100 | 6.00 | **63,609,765** |
| MRC07 | Large | 27,854 | 112×75×190 | 6.85 | **60,962,344** |
| Modified Merchant | Large | 14,496 | 48×30×55 | 5.22 | **41,618,633** |
| Modified Battleship | Large | 13,920 | 122×65×150 | 6.61 | **31,593,579** |
| Modified Hauler | Large | 11,280 | 52×32×58 | 5.62 | **30,091,689** |
| Modified Miner | Large | 10,704 | 58×30×62 | 5.92 | **27,132,959** |
| Captured Roacher | Large | 8,784 | 42×42×50 | 5.34 | **24,681,489** |
| Garbage Dump Ship V2 † | Large | 8,124 | 52×55×140 | 6.12 | **19,894,472** |
| Modified Tanker | Large | 6,858 | 50×38×125 | 6.20 | **16,595,988** |
| Modified Transport | Large | 6,192 | 68×32×85 | 6.17 | **15,061,717** |
| Modified Cargo Hauler | Large | 5,076 | 32×20×88 | 5.15 | **14,771,272** |
| Repurposed Passenger Transport ‡ | Large | 5,160 | 62×42×120 | 6.07 | ≥ 12,742,442 ‡ |
| Modified Scout | Large | 5,520 | 68×25×72 | 6.52 | **12,690,787** |
| Modified Surveyor | Large | 3,200 | 60×38×62 | 6.02 | **7,967,091** |
| Class B Probe | Large | 552 | 30×30×22 | 3.26 | **2,539,281** |
| Class A Probe | Large | 336 | 25×12×35 | 2.84 | **1,774,092** |

### ECHO

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Scarab | Large | 984 | 45×32×20 | 3.82 | **3,859,221** |
| Cargo Freighter B-2 | Large | 1,152 | 48×38×125 | 6.21 | **2,781,857** |
| Cargo Freighter B | Large | 1,152 | 48×38×128 | 6.22 | **2,776,390** |
| Luxury Yacht | Large | 760 | 118×78×110 | 12.05 | **702,508** |
| Cargo Freighter † | Large | 240 | 30×22×108 | 5.66 | **477,137** |
| Small Cargo Ship † | Large | 78 | 25×20×42 | 3.41 | **257,432** |

### PRTH

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Aetos Dios | Large | 25,464 | 205×52×152 | 7.51 | **50,864,805** |
| Apollo | Large | 17,040 | 88×88×70 | 5.85 | **43,724,868** |
| Trident † | Large | 19,224 | 112×40×310 | 8.07 | **33,827,519** |
| Bulk Freighter | Large | 10,332 | 65×15×100 | 7.08 | **21,886,576** |
| Eradicator | Large | 5,568 | 62×32×62 | 6.22 | **13,436,609** |
| The Xiphos † | Large | 5,718 | 62×35×162 | 6.51 | **12,991,695** |
| Artemis | Large | 4,908 | 98×25×95 | 6.76 | **10,893,670** |
| Thunderbolt † | Large | 5,340 | 45×20×135 | 7.16 | **10,677,265** |
| Minotaur | Large | 3,168 | 68×28×102 | 6.48 | **7,331,744** |
| Hoplon † | Large | 2,592 | 58×50×20 | 5.03 | **7,172,400** |
| Bird Of Prey | Large | 1,800 | 82×25×65 | 6.63 | **4,074,647** |
| Speartip † | Large | 1,392 | 32×22×90 | 5.34 | **3,569,740** |
| Speartip-FG † | Large | 624 | 32×18×98 | 5.31 | **1,511,539** |
| Nymph | Small | 135 | 12×12×19 | 1.65 | **1,225,597** |
| Cargo Hauler † | Large | 276 | 32×32×75 | 5.37 | **644,057** |

### BASS

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| AI-Overlord | Large | 15,072 | 68×60×132 | 6.07 | **37,264,284** |
| Sentinel-A | Large | 14,016 | 62×62×90 | 5.77 | **36,459,368** |
| Sentinel-B | Large | 10,752 | 52×48×110 | 5.96 | **27,069,591** |
| DroneCarrier-B | Large | 9,516 | 38×48×95 | 6.10 | **23,395,665** |
| Sentinel-C | Large | 4,860 | 48×38×72 | 6.12 | **11,910,009** |
| Sentinel-F | Large | 3,288 | 58×45×72 | 5.83 | **8,458,380** |
| Sentinel-D | Large | 3,288 | 58×38×72 | 6.00 | **8,214,987** |
| Sentinel-E | Large | 3,288 | 58×32×72 | 6.20 | **7,952,099** |
| Sentinel-M | Large | 924 | 32×35×22 | 3.55 | **3,899,990** |
| Sentinel-G † | Large | 534 | 38×35×22 | 3.75 | **1,602,010** |

### Stations & non-estimated grids

Station structures carry a **saved, built-in shield** (usually with an Enhancer and Modulator) rather than the injected shield the spawn system adds to mobile ships. Station shields use a different capacity regime and, unlike mobile ships, are not guaranteed to come up instantly at full charge (see [Defense Shields](Defense-Shields)). They are **not** power-estimated here.

| Ship | Faction | Note |
|---|---|---|
| Mandir | ECHO | Station — saved shield, different regime |
| Port Royal | ECHO | Station — saved shield, different regime |
| Zenith Trade Hub | PRTH | Station — saved shield, different regime |
| The Crown | PRTH | Station — saved shield, different regime |
| Sentinel Factory | BASS | Station — saved shield, different regime |
| MAYDAY RivalAI Container | Common | Set-dressing — no shield applied |
| SI Loot Pod | Common | Set-dressing — no shield applied |

---

## Caveats — why these are estimates, not stats

The figures above are computed, not observed. Specifically, they assume:

- **Full nameplate power** — every reactor is fueled and every battery is charged, so the whole grid's power capacity is available to the shield. A ship that spawns low on uranium or with drained batteries would have a lower ceiling until refuelled.
- **No Shield Enhancer / Fortify modelled** — the estimate is the *plain-emitter* regime (the one the spawn system injects). A ship that carries an Enhancer *and* runs Fortify while near-stationary can enter a higher capacity regime; among the fleet only GIRR's *Repurposed Passenger Transport* (mobile) plus the stations carry an Enhancer (marked **‡**, shown as a `≥` floor). Note Fortify auto-disables above ~15 m/s, so a moving ship gets little from it regardless. A min-maxed *player* can exceed these figures by combining Enhancer + Fortify + a tight sphere-fit on a minimal hull — but at equal power the plain NPC shield is already in the same tens-of-millions range.
- **Default shield "fit"** — the shield bubble is assumed to sit at its default (loosest) size. If a ship's saved shield is tuned to hug the hull more tightly, its real capacity would be **higher** than shown.
- **Hull-density limiter computed, not assumed** — the block-density and power-density clamps (`CapModifier`) are calculated from each ship's actual block volumes; they come out **1.0 (non-binding) for every ship in the fleet** under this server's `PowerScaler=8`, so they don't reduce any figure here. (A very hollow or extremely power-crammed hull could drop below 1.0, but none of these do.)
- **Bounding box from block layout** — hull dimensions are read from the ship's block positions; multi-cell blocks at the extreme edges are approximated, which can shift the size factor slightly.
- **Source-derived, one specific engine build** — the formula and constants come from the Defense Shields source code (a mid-2024 build). If the deployed server runs a newer version with tweaked math, values would move accordingly.
- **No playtesting** — nothing here has been read from a live server or observed in a fight.

Because of these, individual numbers should be read with a margin of error — the *ordering* and rough *scale* are more reliable than any single exact value. If a figure is ever read directly from the live game, that measured value supersedes the estimate here.

---

*Provenance: estimates generated from the DarkStar Defense Shields source formula (`ShieldCharge.cs`, `ShieldShape.cs`, `ShieldInit.cs`) applied to each prefab's power blocks and dimensions, under this server's confirmed `BaseScaler=150` / `PowerScaler=8` / `SizeScaler=7.5`. Unlike the source-derived mechanics on [Defense Shields](Defense-Shields), the HP figures here are calculated projections, not directly-sourced facts — flagged as estimated and unconfirmed throughout. Regenerated by `.wiki-build/shield_hp_estimate.py`.*

