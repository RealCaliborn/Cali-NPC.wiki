[Home](Home)

# Estimated Shield HP

This page lists an **estimated** maximum shield capacity for every shielded mobile NPC ship in the fleet. For how shields actually behave — recharge, heat, downtime, and how they fail mid-fight — see [Defense Shields](Defense-Shields). For how much shield strength translates into survivability against a given weapon, cross-reference the "vs Shields" column on [Weapons](Weapons).

> ⚠️ **These numbers are estimates, and are not yet confirmed against the live game.** They are calculated directly from the Defense Shields formula in the mod's source code, applied to each ship's power output and hull dimensions under this server's settings. They have **not** been read out of a running server or verified in play. Treat them as a relative guide — which ships are tougher than which, and roughly by how much — rather than exact figures. Real values may differ, especially at the extremes.

## What the numbers are based on — this server's settings

A shield's maximum capacity is not a fixed stat; it is computed from the ship and scaled by server-wide settings. The installed configuration currently matches the listed stock defaults:

| Setting | This server | Stock default | Effect on shield HP |
|---|---|--:|---|
| `BaseScaler` | **175** | 175 | Master multiplier on shield capacity. |
| `PowerScaler` | **1** | 1 | Controls the power-density limiter; compact, high-output grids can be capped. |
| `SizeScaler` | 7.5 | 7.5 | Unchanged from stock — shield-bubble size scaling is default. |

Everything else (grid-size ratios, hull-density scaling, heat behavior) is at stock defaults.

These estimates therefore use the stock capacity and power-density scaling currently installed on the server.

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
| Thunder_Kraken | Large | 48,128 | 90×52×140 | 6.29 | **92,556,389** |
| Kraken † | Large | 22,416 | 90×55×142 | 6.30 | **56,333,124** |
| Leviathan † | Large | 19,140 | 88×52×130 | 6.19 | **49,506,251** |
| Lion Fish | Large | 14,928 | 88×62×125 | 6.11 | **37,035,797** |
| Horror | Large | 5,280 | 92×90×90 | 5.97 | **15,470,442** |
| Chordata † | Large | 5,112 | 32×30×108 | 6.19 | **13,748,721** |
| Lamprey B | Large | 7,260 | 28×22×92 | 5.13 | **12,137,209** |
| Lamprey † | Large | 6,288 | 28×22×110 | 5.57 | **11,762,822** |
| Stingray † | Large | 4,359 | 52×30×88 | 6.35 | **10,955,902** |
| Wraith | Large | 3,264 | 68×68×60 | 5.69 | **10,036,810** |
| Mahi † | Large | 2,820 | 20×20×65 | 3.86 | **7,034,616** |
| Hunter † | Large | 1,272 | 28×25×42 | 3.73 | **5,699,258** |
| Stingbaby | Small | 93 | 8×5×10 | 0.91 | **1,803,420** |
| Urchin B † | Large | 396 | 20×40×32 | 3.64 | **1,744,087** |
| Urchin S † | Large | 396 | 20×40×32 | 3.64 | **1,744,087** |
| StingBro | Small | 88 | 15×4×6 | 0.96 | **1,614,158** |

### GKNT

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Patrol Gunboat D | Large | 10,272 | 38×40×110 | 6.25 | **27,505,557** |
| The Sword of Justice | Large | 8,664 | 98×62×82 | 5.88 | **25,347,288** |
| Patrol Gunboat A | Large | 5,952 | 32×45×90 | 6.32 | **16,476,307** |
| Patrol Gunboat B | Large | 5,952 | 32×48×88 | 6.28 | **16,377,965** |
| Patrol Gunboat C | Large | 5,952 | 32×45×90 | 6.32 | **16,360,043** |
| Saber Heavy Fighter | Small | 78 | 10×4×13 | 1.06 | **1,292,038** |
| Swallow Light Fighter | Small | 36 | 8×4×10 | 0.86 | **730,788** |

### GIRR

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| MRC07 | Large | 27,854 | 112×75×190 | 6.85 | **71,122,734** |
| Modified Battleship | Large | 13,920 | 122×65×150 | 6.61 | **36,859,175** |
| Captured Cruiser | Large | 25,440 | 62×40×100 | 6.00 | **34,351,940** |
| Garbage Dump Ship V2 † | Large | 8,124 | 52×55×140 | 6.12 | **23,210,217** |
| Modified Tanker | Large | 6,858 | 50×38×125 | 6.20 | **19,361,987** |
| Captured Roacher | Large | 8,784 | 42×42×50 | 5.34 | **18,626,319** |
| Modified Transport | Large | 6,192 | 68×32×85 | 6.17 | **16,845,512** |
| Modified Hauler | Large | 11,280 | 52×32×58 | 5.62 | **15,698,542** |
| Repurposed Passenger Transport ‡ | Large | 5,160 | 62×42×120 | 6.07 | ≥ 14,866,182 ‡ |
| Modified Miner | Large | 10,704 | 58×30×62 | 5.92 | **12,675,060** |
| Modified Merchant | Large | 14,496 | 48×30×55 | 5.22 | **12,627,802** |
| Modified Scout | Large | 5,520 | 68×25×72 | 6.52 | **9,462,913** |
| Modified Surveyor | Large | 3,200 | 60×38×62 | 6.02 | **9,294,939** |
| Modified Cargo Hauler | Large | 5,076 | 32×20×88 | 5.15 | **8,752,377** |
| Class B Probe | Large | 552 | 30×30×22 | 3.26 | **2,221,871** |
| Class A Probe | Large | 336 | 25×12×35 | 2.84 | **1,650,892** |

### ECHO

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Scarab | Large | 984 | 45×32×20 | 3.82 | **4,502,424** |
| Cargo Freighter B-2 | Large | 1,152 | 48×38×125 | 6.21 | **3,245,500** |
| Cargo Freighter B | Large | 1,152 | 48×38×128 | 6.22 | **3,239,122** |
| Cargo Freighter † | Large | 240 | 30×22×108 | 5.66 | **556,660** |
| Luxury Yacht | Large | 760 | 118×78×110 | 12.05 | **324,807** |
| Small Cargo Ship † | Large | 78 | 25×20×42 | 3.41 | **300,337** |

### PRTH

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| Typhon | Large | 33,120 | 68×68×102 | 5.85 | **97,018,115** |
| Aetos Dios | Large | 25,464 | 205×52×152 | 7.51 | **59,342,272** |
| Apollo | Large | 17,040 | 88×88×70 | 5.85 | **45,839,263** |
| Trident † | Large | 19,224 | 112×40×310 | 8.07 | **38,004,799** |
| Eradicator | Large | 5,568 | 62×32×62 | 6.22 | **15,676,044** |
| The Xiphos † | Large | 5,718 | 62×35×162 | 6.51 | **15,156,977** |
| Artemis | Large | 4,908 | 98×25×95 | 6.76 | **11,253,980** |
| Thunderbolt † | Large | 5,340 | 45×20×135 | 7.16 | **9,232,694** |
| Minotaur | Large | 3,168 | 68×28×102 | 6.48 | **8,553,701** |
| Bulk Freighter | Large | 10,332 | 65×15×100 | 7.08 | **8,417,534** |
| Hoplon † | Large | 2,592 | 58×50×20 | 5.03 | **6,786,235** |
| Bird Of Prey | Large | 1,800 | 82×25×65 | 6.63 | **4,753,755** |
| Speartip † | Large | 1,392 | 32×22×90 | 5.34 | **4,164,696** |
| Speartip-FG † | Large | 624 | 32×18×98 | 5.31 | **1,763,462** |
| Nymph | Small | 135 | 12×12×19 | 1.65 | **1,429,863** |
| Cargo Hauler † | Large | 276 | 32×32×75 | 5.37 | **751,400** |

### BASS

| Ship | Grid | Total power (MW) | Bounding box (m) | sizeScaler | Est. shield HP |
|---|---|--:|---|--:|--:|
| AI-Overlord | Large | 15,072 | 68×60×132 | 6.07 | **43,474,998** |
| Sentinel Factory † ‡ | Large | 14,064 | 82×100×82 | 5.94 | ≥ 41,008,926 ‡ |
| Sentinel-A | Large | 14,016 | 62×62×90 | 5.77 | **31,143,244** |
| DroneCarrier-B | Large | 9,516 | 38×48×95 | 6.10 | **24,093,896** |
| Sentinel-B | Large | 10,752 | 52×48×110 | 5.96 | **21,024,754** |
| Sentinel-C | Large | 4,860 | 48×38×72 | 6.12 | **9,869,460** |
| Sentinel-F | Large | 3,288 | 58×45×72 | 5.83 | **9,868,110** |
| Sentinel-D | Large | 3,288 | 58×38×72 | 6.00 | **9,584,152** |
| Sentinel-E | Large | 3,288 | 58×32×72 | 6.20 | **8,634,122** |
| Sentinel-M | Large | 924 | 32×35×22 | 3.55 | **4,451,504** |
| Sentinel-G † | Large | 534 | 38×35×22 | 3.75 | **1,869,011** |

### Stations & non-estimated grids

Station structures carry a **saved, built-in shield** (usually with an Enhancer and Modulator) rather than the injected shield the spawn system adds to mobile ships. Station shields use a different capacity regime and, unlike mobile ships, are not guaranteed to come up instantly at full charge (see [Defense Shields](Defense-Shields)). They are **not** power-estimated here.

| Ship | Faction | Note |
|---|---|---|
| Mandir | ECHO | Station — saved shield, different regime |
| Port Royal | ECHO | Station — saved shield, different regime |
| Zenith Trade Hub | PRTH | Station — saved shield, different regime |
| The Crown | PRTH | Station — saved shield, different regime |
| MAYDAY RivalAI Container | Common | Set-dressing — no shield applied |
| SI Loot Pod | Common | Set-dressing — no shield applied |

---

## Caveats — why these are estimates, not stats

The figures above are computed, not observed. Specifically, they assume:

- **Full nameplate power** — every reactor is fueled and every battery is charged, so the whole grid's power capacity is available to the shield. A ship that spawns low on uranium or with drained batteries would have a lower ceiling until refuelled.
- **No Shield Enhancer / Fortify modelled** — the estimate is the *plain-emitter* regime (the one the spawn system injects). A ship that carries an Enhancer *and* runs Fortify while near-stationary can enter a higher capacity regime; among the fleet only GIRR's *Repurposed Passenger Transport* (mobile) plus the stations carry an Enhancer (marked **‡**, shown as a `≥` floor). Note Fortify auto-disables above ~15 m/s, so a moving ship gets little from it regardless. A min-maxed *player* can exceed these figures by combining Enhancer + Fortify + a tight sphere-fit on a minimal hull — but at equal power the plain NPC shield is already in the same tens-of-millions range.
- **Default shield "fit"** — the shield bubble is assumed to sit at its default (loosest) size. If a ship's saved shield is tuned to hug the hull more tightly, its real capacity would be **higher** than shown.
- **Density limiters computed, not assumed** — the block-density and power-density clamps (`CapModifier`) are calculated from each ship's actual block volumes under the installed `PowerScaler=1`.
- **Bounding box from block layout** — hull dimensions are read from the ship's block positions; multi-cell blocks at the extreme edges are approximated, which can shift the size factor slightly.
- **Source-derived, one specific engine build** — the formula and constants come from the Defense Shields source code (a mid-2024 build). If the deployed server runs a newer version with tweaked math, values would move accordingly.
- **No playtesting** — nothing here has been read from a live server or observed in a fight.

Because of these, individual numbers should be read with a margin of error — the *ordering* and rough *scale* are more reliable than any single exact value. If a figure is ever read directly from the live game, that measured value supersedes the estimate here.

---

*Provenance: estimates generated from the DarkStar Defense Shields source formula (`ShieldCharge.cs`, `ShieldShape.cs`, `ShieldInit.cs`) applied to each prefab's power blocks and dimensions, under this server's confirmed `BaseScaler=175` / `PowerScaler=1` / `SizeScaler=7.5`. Unlike the source-derived mechanics on [Defense Shields](Defense-Shields), the HP figures here are calculated projections, not directly-sourced facts — flagged as estimated and unconfirmed throughout. Regenerated by `.wiki-build/shield_hp_estimate.py`.*

