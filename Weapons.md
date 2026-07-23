[Home](Home)

# Weapons

This index covers every weapon family named in the fleet loadouts, using the name each weapon actually shows in the in-game G-menu — not internal mod or framework names. Every figure comes directly from the weapon's own data: name, range, fire rate, damage, and shield interaction. See "Reading this page" at the bottom for how these figures were built and what their limits are.

## Shields in combat

A shield doesn't fail only when its health bar hits zero. The shield system tracks charge and heat together, and once a shield drops below roughly 60% of its heat-adjusted charge, every further hit gets a real, escalating chance to skip the shield's health pool entirely and land on the hull directly — climbing from effectively 0% at that threshold to roughly a 1-in-3 chance per hit once a shield is fully drained and overheated. This is a property of the shield's own condition, not the attacking weapon, and it applies no matter what's firing. It's why sustained, focused fire against one target is so much more effective than spreading damage across several — a shield that's merely dented gets none of this benefit, but one driven into the red starts leaking damage through on its own.

On top of that condition-based chance, every weapon also has its own fixed multiplier for damage dealt to shields specifically, independent of its listed DPS — see the "vs Shields" column in each table below. A few weapons go further still, with damage that bypasses a shield outright regardless of its condition; those are called out in their own row notes.

## Beams

| In-game weapon | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---:|---|---|
| T1 PDX Laser / PDX Laser T2 / PDT Point Defense Turret family | 2,500 m (PDT: 1,000 m, minimum 50 m) | 6,000 | 600–1,000 (PDT: 300) | 10x | Hitscan laser beam; energy-fed | Use armor, angle, cover, and range; point defense cannot intercept a beam. |
| Discoball Laser AMS | 1,500 m | 14,400 | 187 | baseline | Continuous energy beam | Break line of sight or stay outside its short envelope. |
| T1 Gimbal Laser / T1 Gimbal Laser Armored | 2,500 m | 6,000 | 600 | 10x | Continuous energy beam | Use armor, angle, cover, and range. |
| Guardian T4 Beam (5-barrel) | 2,500 m | 24,000 | 24,000 | 10x | Continuous energy beam | Use armor, angle, cover, and range; this is the heaviest beam mount in the fleet. |
| Tetra Interior Defense Laser | 1,000 m | 14,400 | 50 | 10x | Energy beam | Stay outside its close defensive arc. |
| T3 Fixed Laser | 2,500 m | 7,200 | 4,800 | 10x | Fixed energy beam | Move off the nose and damage attitude control. |
| T2 Fixed Laser / T2 Gimbal Laser / T2 Gimbal Laser Armored | 2,500 m | 6,000 | 1,000 | 10x | Fixed energy beam | Deny a stable forward pass. |
| Ion Cannon | 2,500 m | 2,400 | 2,400 | 8x | Ion beam | Use cover and do not linger in merchant defensive arcs. |
| Gladius Heavy Laser | Laser 2,500 m; ion 750 m | — | 4,808 | 10x (laser) / 50x (ion) | Dual laser and ion beams; burst-cycle combined figure | Use armor, cover, angle, and range. |

## Energy bolts

| In-game weapon | Maximum range | DPS each | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---|---|
| XP1 - Laser Turret | 800 m | 400 | baseline | Energy-bolt projectile; burst-cycle rate | Keep Stingbaby swarms outside their overlapping short arcs; dodge projectile fire. |
| EX-Blaster | 1,200 m | 2,000 | baseline | Energy-bolt projectile; 250 damage per bolt | Change vector and deny close fighter passes. |
| Nova Strike Turret (3-barrel) | 4,500 m, will not engage inside 500 m | 13,750 | 9x | Plasma projectile | Get inside its 500 m minimum range and it cannot fire back; otherwise maneuver and avoid clustering armor around critical blocks. |
| Fixed 10MJ Plasma Cannon | Unresolved | TBD | 3x | Plasma ammunition; its fire-rate/burst configuration produces no stable DPS value | Treat fighter passes as dangerous regardless. |

## Ballistic cannon

| In-game weapon | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---:|---|---|
| 100mm Gun Turret | 2,500 m | ~150 | ~150 | 4x | Shells plus short-range flak; flak's own contribution is not included in this figure | Maneuver against shells and expect flak near the ship. |
| 203mm Gun Turret | 3,500 m | 4,000 (AP) | 3,333 | 1.5x (AP) / 4x (HE/flak) | AP/HE shell | Spread critical systems against explosive splash; maneuver against AP fire. |
| 300mm Gun Turret | 4,000 m | 17,000 | 17,000 | 1.5x (AP) / 6x (HE) | AP shell | Avoid steady straight-line approaches. |
| 400mm Gun Turret | 5,000 m | 55,000 | 55,000 | baseline–6x (round-dependent) | AP shell | Use mobility and cover; prioritize the turret on capital hulls. |
| 500mm Gun Turret (main gun + 2 point-defense gatlings) | 5,000 m main gun; 1,200 m gatlings | 166,000 | 8,857 | 1.5x–10x (round-dependent)¹ | AP shell | Never approach a boss on a constant vector. |
| Slinger AC 150mm | 2,500 m | 40,000 | 40,000 | baseline | Autocannon ammunition | Do not trade sustained broadsides inside its range. |
| Tiger AC 150mm / Crouching Tiger AC 150mm | 2,500 m | — | 1,341 | baseline | Unguided 150 mm shells; four-round bursts with cooling/reload pauses — the burst-cycle figure is the real sustained rate | Dodge the unguided fire or stay outside its range. |
| MA Blister Turret family | 1,250 m | 9,600 | 3,200 | 1.5x | Unguided 30 mm shells | Dodge or outrange the short autocannon envelope. |
| The Spicy Meatball Turret | 1,250 m | 9,600 | 9,600 | 1.5x | Unguided 30 mm shells | Deny the short firing window and maneuver. |
| Heavy Bolter | 3,000 m | 20,625 | 3,094 | 1.3x | Bolter ammunition; eight-round bursts | Range control or fast focus fire prevents the bank from accumulating damage. |
| Paladin Cannon | 3,000 m | — | 2,788 | 7x² | Heavy cannon ammunition; burst-cycle figure | Stay beyond the brawler envelope or disable it early. |
| 30mm AutoCannon Turret | 1,200 m | 500 | 500 | 0.5x–1.2x (round-dependent) | Light cannon ammunition | Stay outside its short envelope or suppress the mount. |
| 30mm CIWS Turret | 1,200 m | 5,000 | 5,000 | 0.5x–1.2x (round-dependent) | Point-defense ammunition | It is short ranged but effective against light craft and incoming ordnance. |
| 30mm Rotary Cannon | 2,200 m | 2,500 | 2,500 | 1.2x | Fixed gatling mount; gatling ammunition | Move off the firing axis or remain outside its range. |
| Gatling Gun / Turret | 800 m | 500 | 500 (fixed-gun figure; turret variant not separately modeled) | n/a (vanilla) | 25×184 mm NATO | Avoid hovering close to fighters or exposed station surfaces. |
| Interior Turret | 800 m | 300 | 300 | n/a (vanilla) | Rifle ammunition | A character and boarding hazard; remain behind cover. |
| Large-Calibre Cannon (vanilla Autocannon) | Unresolved | TBD | TBD | n/a (vanilla) | Large-calibre shells; fire rate is 80 rounds/min with a 12 s reload, but ammo damage isn't in the available source data | Avoid a steady approach regardless. |

¹ The 500mm Gun Turret's rare nuclear-tipped Casaba round, if it lands, cascades into a chain of sub-munitions that fully bypass shields regardless of condition — its standard AP and HE fire has no such effect.
² Paladin Cannon also has a small, constant ~2% chance per hit to bypass a shield outright, regardless of its condition.

## Railguns, Coilguns & MACs

| In-game weapon | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---:|---|---|
| Mark 15 Breakwater (3-barrel) | 5,500 m | 58,125 | 58,125 | 1.5x–2.5x (round-dependent) | Heavy railgun ammunition | Avoid predictable vectors; use cover where available. |
| 11A2R1 Deckgun | 4,000 m | 2,100 | 2,100 | 1.5x–2.5x (round-dependent) | Coilgun ammunition | Use the same anti-railgun movement: no constant vector. |
| Mark II MAC | Map-wide (sync-distance cap) | 42,750 | 42,750 | 4x–5x | 42,750-damage fixed MAC round | Force the hull to turn and spoil its bow-on solution. |
| Mark IX MAC | Map-wide (sync-distance cap) | 57,000 | 934 | 4x–5x | Fixed MAC ammunition; burst-limited (single shot, ~61 s cycle) | Move laterally and attack the firing axis; damage forward aim or thrust. |
| Railgun250mm (fixed) | 10,000 m | 16,250 | 1,806 | 1.5x | 250 mm, 32,500-damage slug | Use lateral motion and distributed systems. |
| 250mm Railgun Turret (4-hardpoint: 3 barrels + designator) | 5,000 m | 92,083 | 50,556 | 1.5x | 250 mm, 32,500-damage slug per barrel | Use lateral motion and distributed systems; this is the heaviest railgun mount in the fleet. |
| Railgun150mm (fixed) | 10,000 m | 9,000 | 1,125 | 1.5x | Railgun ammunition | Nymph can snipe from far outside normal fighter range. |
| 150mm Railgun Turret | 4,000 m | 6,000 | 3,000 | 1.5x | Railgun ammunition | Keep changing speed and heading. |
| Railgun75mm (fixed) | 8,000 m | 3,100 | 581 | 1.5x | 75 mm railgun ammunition | Keep changing speed and heading. |
| 75mm Railgun Turret | 3,000 m | 3,100 | 775 | 1.5x | 75 mm railgun ammunition | Keep changing speed and heading. |

*The 500mm Gun Turret is listed once, under Ballistic Cannon, since it's a conventional naval gun rather than a railgun or MAC, despite superficially similar naming.*

## Guided missiles & torpedoes

| In-game weapon | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---:|---|---|
| M-1 Torpedo | 10,000 m | 16,000 (alpha strike) | — | 0.8x | Guided torpedo; direct plus fragmentation; shown as a per-shot alpha figure, not a rate | Layer point defense, maneuver, and avoid presenting clustered systems. |
| MA Derecho Missile Storm | 4,500 m | 6,000 | 6,000 | 1.5x | Guided missile | Use point defense and lateral movement against massed racks. |
| M-8 Destroyer Launcher | 4,000 m | 31 | 31 | 0.7x | Guided missile; burst-cycle figure | Individually light; saturation is the real risk. |
| M-2 Destroyer Launcher | 2,000 m | 500 | 500 | baseline | Guided missile | Deny the short launch window and use point defense. |
| Rocket Launcher | 1,000 m | 200 | 200 | n/a (vanilla) | 200 mm missile | Keep fighters from settling into close attack passes. |
| M42 / M58 Archer Missile Pods | 10,000 m (M58 small-grid variant: 7,500 m) | ~0.5 | ~0.5 | baseline | Guided explosive missile pod; low materiality | Use point defense and maneuver. |
| M-12 Swarmer | Unresolved | TBD | TBD | 0.8x | Guided swarm missiles | Expect saturation and keep point defense layered. |
| Shiva Missile Pod | 12,500 m | — | ~0 direct | baseline | Guided nuclear torpedo; about 50 m blast radius, ~825k damage | Intercept at distance and spread critical systems; raw DPS is misleading. |

## Area & special

| In-game weapon | Maximum range | DPS each | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---|---|
| EMP Turret | 750 m | ~0 | n/a | Short-range ion discharge beam; despite the name, the weapon's own data has EWAR disabled — no shield/power disruption effect exists | Stay outside its very short range. |
| Armed warhead | Contact / proximity | Not rated | n/a | Area explosion | Do not linger beside crippled warhead-carrying hulls. |

## Drones

| In-game weapon | Maximum range | DPS each | vs Shields | Damage / ammunition | Practical counterplay |
|---|---:|---:|---:|---|---|
| Guardian AI Launcher | — | 0 direct | 20x (drone's own fire) | Deploys armed autonomous drones | Destroy or suppress the carrier while tracking the independent drones. |

---

## Reading this page

Weapon names are the ones shown in the in-game G-menu, not the mod's internal names. Ranges and damage are maximum definition values, checked directly against each weapon's own data. Mount arcs, target motion, projectile travel, and ammunition can reduce practical output.

Two DPS figures are shown wherever they meaningfully differ:

- **Nominal DPS** — the raw damage rate while a weapon is actively firing, as if it never had to stop.
- **Sustained DPS** — what it can actually keep dishing out over a real fight, once its true throttle kicks in: some weapons overheat and need to cool down before their next shot, others fire in short bursts with a reload pause between them. Where only one figure is shown, the weapon has no such throttle, or its burst-cycle rate already is the honest number.

Multi-barrel or multi-mount weapon systems — a turret built from several independent guns, for example — have every one of their firing points added together rather than counted as a single mount. Torpedoes and guided missiles are shown as their per-shot damage rather than a rate, since real output depends on reload time and whether they actually connect.

Several weapons fire from a pool of multiple ammo definitions rather than one. Distinguishing a genuine second selectable round (like an AP/HE choice) from an impact-triggered fragment or sub-munition (a shrapnel burst, a follow-up detonation stage) isn't guesswork — the weapon framework's own data marks every ammo type as directly-fireable or not, which is what this page's per-weapon figures and "vs Shields" values are built from. Where a weapon's selectable rounds differ meaningfully in their shield behavior, that's noted as a range rather than a single number.

A handful of weapons are marked **Unresolved** or **TBD** rather than guessed at — their damage can't be reliably determined, usually because the weapon's own data is incomplete or it comes from a third-party source that isn't fully documented. A few vanilla and other-mod weapons use estimated figures where the underlying data isn't accessible; those are labeled **estimated**.

**A note on range.** The figures above reflect a weapon's output at close-to-moderate range. The railgun family in particular — Railgun250mm/150mm/75mm and their turreted versions — actually loses damage the further its shot has to travel, dropping to about half by the time it reaches its listed maximum range. Discoball Laser AMS falls off even sooner, down to less than a third of its close-range damage at long range. The heavy gun turrets (300/400/500mm) and Heavy Bolter don't have this problem — their damage holds steady across their whole range. So a ship built around heavy railguns hits hardest up close; don't expect the same punch from it at the far edge of its range.

**A note on shields.** The "vs Shields" figures and the shield-condition mechanic described above both reflect this mod's default settings. The underlying weapon and shield systems both support server-side override files that can change these values on a per-world basis, but those files live in a world's own save data, not in any mod's content — Cali-NPC ships no such override, so what's documented here is what any unmodified world will see.
