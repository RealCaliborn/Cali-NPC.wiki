[Home](Home)

# Weapons

This index covers every weapon family in the fleet loadouts under its in-game G-menu name rather than its internal mod name. The figures come from each weapon's definitions and show raw output before applying the target's armor, block resistance, grid size, range falloff, or server settings.

Rows marked *(not currently used)* cover weapons provided by the underlying mods but not yet mounted on a current-generation Cali-NPC ship. They are documented so future ship builds can use their real stats without re-deriving them.

## What a weapon can target

The **Targets** column reflects each weapon's actual WeaponCore targeting configuration (which threat types it will engage), not its name:

- **Ships** — engages grids. This is a real threat to your hull and shields.
- **Ships + point defense** — engages grids *and* intercepts incoming missiles/meteors. Still a real threat to your ship; the point-defense role is secondary.
- **Point defense only** — engages only projectiles, meteors, and/or characters, and **never fires on ships**. These weapons shoot down incoming missiles (or repel boarders); they do **no** damage to your hull or shields no matter what their raw DPS or shield multiplier says. Four weapons are in this class: the **PDT Point Defense Turret**, the **Discoball Laser AMS**, the **Tetra Interior Defense Laser**, and the *(not currently used)* **EX1 - Point Defense**.

Because point-defense-only weapons cannot damage a ship, they are **excluded from every anti-ship DPS total** on the [fleet pages](VOID-Fleet) and the [Danger Scale](Danger-Scale). A ship's listed firepower is the sum of its ship-targeting weapons only; any point-defense mounts it also carries are noted but contribute 0 to the total. What those mounts *do* contribute is a defensive screen: they shoot down incoming missiles and torpedoes before impact — see [Shooting down ordnance](Ammo#shooting-down-ordnance).

## What the numbers mean in a fight

The tables compare **raw weapon output**, not guaranteed integrity loss. Space Engineers and WeaponCore apply the target's properties after a shot's base damage is calculated:

| What is hit | How damage is handled |
|---|---|
| Vanilla light or heavy armor | The round's armor scaling applies. Heavy armor has much more integrity, but is not a universal fixed-percentage damage reduction. Slopes, corners, panels, and other shapes can have different integrity and deformation even when they share an armor class. |
| Ordinary functional (non-weapon) block | Treated as non-armor unless a mod explicitly registers it as armor. The round's non-armor scaling applies; reactors, batteries, thrusters, conveyors, doors, cargo, production blocks, and cockpits fall into this group. |
| Any WeaponCore weapon block | Substantially tougher than a normal block, and **not** an ordinary non-armor target. At session start WeaponCore overwrites each weapon block's general damage multiplier with its mount's `DurabilityMod`, replacing whatever the block's own definition said. Most fleet weapons use `0.25` — they take only 25% damage (four times as durable): most MA lasers, Meatball/Blister guns, Heavy Bolter, Paladin, Nova Strike, the Slinger/Tiger cannons, the M-1/M-2/M-8/M-12 launchers, the Guardian AI launcher, and more. Exceptions: the ordnance launchers (M42/M58 Archer pods, Moray, M870 Rampart, M1024 Sabre, Shiva) use `0.5` (half damage); the Guardian T4 drone beam uses `0.20`; and the **Ion Cannon is the only weapon with no reduction at all (`1.0`, full damage)**. Weapons that set no value — the large conventional turrets, the MACs, and the railguns — fall back to WeaponCore's runtime default of `0.25` on large grids and `0.05` on small grids. |
| AQD armored thruster or armored conveyor | Registered as light armor, with no additional energy or kinetic resistance. |
| AQD reinforced window | Registered as heavy armor, with no additional energy or kinetic resistance. |
| AQD extended light/heavy armor shapes | Follow their matching light/heavy armor class, with no additional resistance. |
| Buster block family | All six Buster subtypes count as heavy armor. The Armor Block, Window, and Passage also have a `0.5` general damage multiplier in their own definition; the Conveyor, Camera, and Passage Crossing do not. These are armor/utility blocks, not weapons, so the WeaponCore durability override above does not touch them. |
| MA laser armor panels | Count as heavy armor and have a `0.5` general damage multiplier. Their custom resistance divisors (`0.95` energy, `0.82` kinetic) actually increase received damage slightly rather than reducing it. |
| Durasteel / Beskar | Durasteel counts as heavy armor with the same `0.95` energy/`0.82` kinetic divisors. Beskar counts as light armor with a `0.96` kinetic divisor. These values are divisors, so values below `1` increase damage. |
| XB3 Beam / Pulse Battery (worked example) | Its block definition carries a `0.5` multiplier, but its WeaponCore mount sets `DurabilityMod = 0.25`, and the runtime override wins — so it actually takes 25% damage, not 50%. This is why a weapon block's own `.sbc` value cannot be read on its own; the mount's `DurabilityMod` (or the default) is what applies in game. |
| Rotor, hinge, piston, wheel, connector, or landing gear | No special universal weapon-damage resistance was found. Each block uses its own integrity and deformation values. Mechanical heads and attached subgrids are separate structures, so breaking the joint can matter more than exhausting the whole assembly's combined integrity. |
| Other vanilla or dependency block | No non-default general weapon-damage multiplier was found. Its own integrity, the ammo's armor/non-armor and grid-size scaling, and any blast or fragment contact determine the result. |

Observed output can differ further for five reasons:

- **Grid size:** most small-grid weapons suffer an additional penalty against large-grid targets unless their ammunition overrides it.
- **Scaling exceptions:** Heavy Bolter, Paladin Cannon, and Nova Strike ammunition set `NoGridOrArmorScaling`, so WeaponCore ignores their armor-class and grid-size scaling entirely. They deal the same base damage to light armor, heavy armor, and non-armor blocks (their shield multipliers still apply), so the "armor class applies" and small-grid-penalty rules above do **not** apply to these three — any dramatic light/heavy/non-armor values in their definitions are dead.
- **Range:** railguns and the Discoball Laser AMS lose damage over distance. Most other weapons do not.
- **Impact pattern:** explosive, fragmenting, and penetrating rounds only reach their full payload when the relevant blast, fragments, or follow-up hits connect.
- **Deformation:** block `DeformationRatio` and ammo deformation settings control bending and collateral deformation, not a simple integrity-damage multiplier. They must not be multiplied into DPS.

## Shields in combat

A shield can fail before its health bar reaches zero: sustained damage creates an escalating chance for attacks to bypass it. This normally applies regardless of what is firing; the Guardian drone's ammunition is an explicit anti-penetration exception. See [Defense Shields](Defense-Shields) for the full mechanic, including capacity, recharge, and heat.

On top of that condition-based chance, WeaponCore ammunition can have a fixed shield-damage multiplier independent of listed DPS; vanilla weapons do not use this WeaponCore field. See the "vs Shields" column below. A few rounds also bypass shields directly, as noted in their rows.

## Beams

| In-game weapon | Targets | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---|---:|---:|---:|---:|---|---|
| T1 PDX Laser / T1 Gimbal Laser (+ Armored variant) | Ships + point defense | 2,500 m | 600 | 600 | 10x | Hitscan laser beam; energy-fed; also intercepts missiles/meteors, but does fire on ships | Use armor, angle, cover, and range. |
| PDX Laser T2 / T2 Fixed Laser / T2 Gimbal Laser (+ Armored variant) | Ships | 2,500 m | 2,400 | 2,400 | 10x | Continuous energy beam | Deny a stable forward pass. |
| PDT Point Defense Turret | **Point defense only** | 1,000 m (minimum 50 m) | 300 | 300 | 10x (moot vs ships) | Hitscan laser beam. Its targeting engages only projectiles and meteors — it never fires on ships or characters, so it contributes nothing to anti-ship or anti-shield damage; its role is shooting down incoming missiles. | It cannot damage your hull or shields — but it *will* shoot down your missiles and torpedoes ([ordnance has hit points](Ammo#shooting-down-ordnance)). Against a ship carrying these, favor guns or beams over guided weapons. |
| T3 Fixed Laser | Ships | 2,500 m | 7,200 | 4,800 | 10x | Fixed energy beam | Move off the nose and damage attitude control. |
| Guardian T4 Beam (5-barrel) | Ships | 2,500 m | 72,000 | 24,000 | 10x | Continuous energy beam; the heaviest beam mount in the fleet | Use armor, angle, cover, and range. |
| Discoball Laser AMS | **Point defense only** | 1,500 m | 420 | 187 | baseline (moot vs ships) | Continuous energy beam. "AMS" is literal — its targeting engages only projectiles and meteors; it never fires on ships or characters and contributes nothing to anti-ship damage. Its job is intercepting incoming missiles. | It cannot damage your hull — but it will shoot down your missiles and torpedoes. A ship with a heavy Discoball bank (Leviathan, Captured Cruiser, Stingray) is well screened against guided ordnance; hit it with guns or beams instead. |
| Tetra Interior Defense Laser | **Point defense / anti-personnel** | 1,000 m | 50 | 50 | 10x (moot vs ships) | Energy beam. Its targeting engages only projectiles, meteors, and characters (boarders) — it never fires on ships, so it contributes nothing to anti-ship or anti-shield damage. | Ignore for ship combat; it can intercept your missiles and is a hazard to characters on foot, but it cannot touch your hull. |
| Ion Cannon | Ships | 2,500 m | 2,400 | 2,400 | 8x | Ion beam | Use cover and do not linger in merchant defensive arcs. |
| Gladius Heavy Laser | Ships | Laser 2,500 m; ion 750 m | 14,460 | 9,608 | 10x (laser) / 50x (ion) | Twin-muzzle laser beam (2 concurrent barrels) plus a single ion beam; burst-cycle combined figure | Use armor, cover, angle, and range. |
| EX1 - Beam Cannon *(not currently used)* | Ships | 3,000 m | 7,200 | 3,600 | baseline | Continuous energy beam; 4 s firing window per 4 s reload (50% duty cycle) | Cannot track anything faster than ~70 m/s relative — trivially outrun or juke. |
| XB1 - Beam Battery *(not currently used)* | Ships | 2,500 m | 3,600 | 1,800 | baseline | Continuous energy beam; 5 s firing window per 5 s reload (50% duty cycle) | Its reload window is a safe re-engage point; also targets exposed crew directly. |
| XB3 - Beam Battery *(not currently used)* | Ships | 4,000 m | 21,600 | 10,800 | baseline | Continuous energy beam, 3 concurrent muzzles; 10 s firing window per 10 s reload (50% duty cycle) | Ignores targets under 10 m in size (fighters, missiles, most small-grid craft) entirely. |
| EX1 - Point Defense *(not currently used)* | **Point defense only** | 800 m | 600 | 600 | baseline | Continuous energy beam; targets projectiles/meteors only, cannot engage grids or characters | Irrelevant to direct ship-to-ship combat; a pure missile/meteor point-defense picket. |

## Energy bolts

| In-game weapon | Targets | Maximum range | DPS each | vs Shields | Damage / ammunition | Practical counterplay |
|---|---|---:|---:|---:|---|---|
| XP1 - Laser Turret | Ships | 800 m | 400 | baseline | Energy-bolt projectile; burst-cycle rate | Keep Stingbaby swarms outside their overlapping short arcs; dodge projectile fire. |
| EX-Blaster | Ships | 1,200 m | 1,385† | baseline | Energy-bolt projectile; 250 damage per bolt (this is the anti-ship EX-Blaster, distinct from the point-defense-only "EX1 - Point Defense") | Change vector and deny close fighter passes. |
| XB1 - Pulse Battery *(not currently used)* | Ships | 2,500 m | 1,500† | baseline | Energy-bolt projectile; 3,000-damage bolt + 500 splash (2 m); two-shot magazine then a 3 s reload | Only fires twice before a passive window — press the advantage during its downtime. |
| XB3 - Pulse Battery *(not currently used)* | Ships | 4,000 m | 2,609† | baseline | Energy-bolt projectile; 10,000-damage bolt (5 m spread); three-shot magazine then a 10 s reload | Brutal duty cycle — fully idle for 10 s after every 3-shot burst; ignores targets under 10 m. |
| Nova Strike Turret (3-barrel) | Ships | 4,500 m, will not engage inside 500 m | 13,750 | 9x | Plasma projectile | Get inside its 500 m minimum range and it cannot fire back; otherwise maneuver and avoid clustering armor around critical blocks. |
| Fixed 10MJ Plasma Cannon | Ships | Unresolved | TBD | 3x | Plasma ammunition; its fire-rate/burst configuration produces no stable DPS value | Treat fighter passes as dangerous regardless. |

† These weapons cycle between a firing burst and a reload/recharge window; the figure shown is the sustained (real average) rate. Burst-only (nominal) DPS: EX-Blaster 2,000, XB1 Pulse Battery 6,000, XB3 Pulse Battery 20,000.

## Ballistic cannon

| In-game weapon | Targets | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---|---:|---:|---:|---:|---|---|
| 100mm Gun Turret | Ships + point defense | 2,500 m | ~150 | ~150 | 4x | Shells plus short-range flak; flak's own contribution is not included in this figure | Maneuver against shells and expect flak near the ship. |
| 203mm Gun Turret / 203mm Single Gun Turret *(not currently used)* | Ships + point defense | 3,500 m (AP/HE ammo travels to 8,000 m) | 4,000 (AP) | ~3,333 | 1.5x (AP) / 4x (HE/flak) | AP shell (headline); HE flak-fuze and impact-fuze rounds also selectable | Spread critical systems against explosive splash; maneuver against AP fire. |
| 203mm Howitzer (fixed) / BD203mm Howitzer Turret *(both not currently used)* | Ships | Fixed: ammo travels up to 20,000 m (HE) / 3,500 m (flak); turret AI targets to 5,000 m | Unresolved | TBD | 4x (HE) / 3x (flak) | Variable-charge, unguided carrier shells spawn staged submunitions and up to 50 fragments; actual damage depends on how much of the chain connects | Deny line of sight. The fixed mount can lob HE far beyond normal weapon range; the turret itself only acquires targets within 5 km. |
| 300mm Gun Turret | Ships | 4,000 m | 17,000 | 17,000 | 1.5x (AP) / 6x (HE) | AP shell | Avoid steady straight-line approaches. |
| 400mm Gun Turret | Ships | 5,000 m | 55,000 | 55,000 | baseline–6x (round-dependent) | AP shell | Use mobility and cover; prioritize the turret on capital hulls. |
| 500mm Gun Turret (main gun + 2 point-defense gatlings) | Ships + point defense | 5,000 m main gun; 1,200 m gatlings | 166,000 | 8,857 | 1.5x–10x (round-dependent)¹ | AP shell (main gun engages ships; its two gatling sub-turrets also intercept ordnance) | Never approach a boss on a constant vector. |
| Slinger AC 150mm | Ships | 2,500 m | 2,000 | 2,000 | baseline | Autocannon ammunition | Do not trade sustained broadsides inside its range. |
| Tiger AC 150mm / Crouching Tiger AC 150mm | Ships | 2,500 m | — | 1,341 | baseline | Unguided 150 mm shells; four-round bursts with cooling/reload pauses — the burst-cycle figure is the real sustained rate | Dodge the unguided fire or stay outside its range. |
| Tiger AC 30mm *(not currently used)* | Ships | 1,500 m (ammo travels to 2,000 m) | 16,000 | 561 | 1.5x | Unguided 30 mm shells; four-round bursts with cooling/reload pauses — the burst-cycle figure is the real sustained rate | Dodge the unguided fire or stay outside its range. |
| MA Blister Turret family | Ships + point defense | 1,250 m | 9,600 | 3,200 | 1.5x | Unguided 30 mm shells | Dodge or outrange the short autocannon envelope. |
| The Spicy Meatball Turret | Ships + point defense | 1,250 m | 28,800 | 28,800 | 1.5x | Unguided 30 mm shells; three independent barrels fire concurrently, continuously (no burst-reload gap) | High continuous DPS at close range — use cover and avoid lingering within its envelope. |
| Heavy Bolter | Ships | 3,000 m | 20,625 | 3,094 | 1.3x | Bolter ammunition; eight-round bursts | Range control or fast focus fire prevents the bank from accumulating damage. |
| Paladin Cannon | Ships | 3,000 m | — | 2,788 | 7x² | Heavy cannon ammunition; burst-cycle figure | Stay beyond the brawler envelope or disable it early. |
| 30mm AutoCannon Turret / 30mm AutoCannon (fixed) *(not currently used)* / 30mm AutoCannon Turret SG *(not currently used)* | Ships + point defense | 1,200 m | 500 | 500 | 0.5x–1.2x (round-dependent) | Light cannon ammunition; all three mounts (turreted, fixed, alternate-model turret) share identical stats | Stay outside its short envelope or suppress the mount. |
| 30mm CIWS Turret | Ships + point defense | 1,200 m | 5,000 | 5,000 | 0.5x–1.2x (round-dependent) | Point-defense ammunition; despite the name it does engage ships, not just ordnance | It is short ranged but effective against light craft and incoming ordnance. |
| M910 Rampart / M1024 ASW-AC 30mm (fixed fighter mount, encased variant) *(not currently used)* | Ships + point defense | 1,500 m (ammo travels to 3,000 m) | 1,080 | 1,080 | baseline | 180-damage HE rounds with a small 0.5 m splash; large-grid turret, small-grid turret, and fixed small-craft mount all share identical stats; engages ships as well as ordnance | Effective point-defense/anti-fighter gun; weak per-hit against armor. |
| M870 Rampart *(not currently used)* | Ships + point defense | 1,250 m (ammo travels to 3,000 m) | 1,260 | 1,260 | baseline | Same 180-damage HE round as the M910 Rampart, in a higher-muzzle-count mount; engages ships as well as ordnance | Effective point-defense/anti-fighter gun; weak per-hit against armor. |
| 30mm Rotary Cannon | Ships | 2,200 m | 2,500 | 2,500 | 1.2x | Fixed gatling mount; gatling ammunition | Move off the firing axis or remain outside its range. |
| Gatling Gun / Turret | Ships | 800 m | 500 | 500 (fixed-gun figure; turret variant not separately modeled) | n/a (vanilla) | 25×184 mm NATO | Avoid hovering close to fighters or exposed station surfaces. |
| Interior Turret | Ships + crew | 800 m | 300 | 300 | n/a (vanilla) | Rifle ammunition; vanilla interior turret, engages nearby grids and characters | A character and boarding hazard; remain behind cover. |
| Large-Calibre Cannon (vanilla Autocannon) | Ships | Unresolved | TBD | TBD | n/a (vanilla) | Large-calibre shells; fire rate is 80 rounds/min with a 12 s reload, but ammo damage isn't in the available source data | Avoid a steady approach regardless. |

¹ The 500mm Gun Turret's rare nuclear-tipped Casaba round itself doesn't bypass shields on impact, but the moment it lands it triggers a chain of sub-munitions that do — including a real EMP field in the chain's final stage. Its standard AP and HE fire has no such effect.
² Paladin Cannon also carries a small, ~2% chance per hit to bypass a shield outright on top of everything above.

## Railguns, Coilguns & MACs

| In-game weapon | Targets | Maximum range | Nominal DPS | Sustained DPS | vs Shields | Damage / ammunition | Practical counterplay |
|---|---|---:|---:|---:|---:|---|---|
| Mark 15 Breakwater (3-barrel) | Ships | 5,500 m | 58,125 | 58,125 | 1.5x–2.5x (round-dependent) | Heavy railgun ammunition | Avoid predictable vectors; use cover where available. |
| Mark 40 Spitfire *(not currently used)* | Ships | 4,500 m (ammo travels to 8,500 m) | 7,500 | 6,000 | 1.5x (AP) | AP/HE/Guided-selectable coilgun ammunition; 6-round magazine then a 1.5 s reload; HE and Guided rounds trade direct damage for blast/fragment payload | Avoid predictable vectors; use cover where available. |
| M66 Sentry *(not currently used)* | Ships + point defense | 3,500 m (ammo travels to 6,000 m) | 3,000 | 643 | baseline | AP coilgun ammunition, 6-round bursts with a 3.7 s reload pause; also carries a semi-smart anti-fighter/missile flak round | Exploit its reload window; dumb AP fire is dodgeable and PD-interceptable. |
| 11A2R1 Deckgun | Ships | 4,000 m | 2,100 | 2,100 | 1.5x–2.5x (round-dependent) | Coilgun ammunition | Use the same anti-railgun movement: no constant vector. |
| Mark II MAC | Ships | Map-wide (sync-distance cap) | 42,750 | ~2,036 | 4x–5x³ | 42,750-damage fixed MAC round; its one-round magazine produces a ~20 s reload after each shot | Force the hull to turn and spoil its bow-on solution. |
| Mark IV MAC *(not currently used)* | Ships | Map-wide (sync-distance cap) | 42,750 | ~2,036 | 4x–5x³ | 42,750-damage fixed MAC round (Low Power); High Power selectable trades a slow charge for a ~256,700-effective fragment strike | Force the hull to turn and spoil its bow-on solution. |
| Mark IX MAC | Ships | Map-wide (sync-distance cap) | 57,000 | ~934⁵ | 4x–5x³ | Fixed MAC ammunition; one shot followed by a ~60 s WeaponCore reload — the physical magazine contains three rounds, but it does not create a three-shot burst | Move laterally and attack the firing axis; damage forward aim or thrust. |
| Series 8 MAC *(not currently used)* | Ships | Map-wide (sync-distance cap) | 400,000 | ~6,557 | 3x–4x⁴ | 400,000-damage fixed MAC round (Low Power) — the hardest-hitting weapon in the mod; High Power trades an even slower 61 s charge for a ~2,887,300-effective fragment strike | Force the hull to turn and spoil its bow-on solution; its charge cycle is long enough to punish any hesitation. |
| Railgun250mm (fixed) | Ships | 10,000 m | 16,250 | 1,806 | 1.5x | 250 mm, 32,500-damage slug | Use lateral motion and distributed systems. |
| 250mm Railgun Turret (4-hardpoint: 3 barrels + designator) | Ships | 5,000 m | 92,083 | 50,556 | 1.5x | 250 mm, 32,500-damage slug per barrel | Use lateral motion and distributed systems; this is the heaviest railgun mount in the fleet. |
| Railgun150mm (fixed) | Ships | 10,000 m | 9,000 | 1,125 | 1.5x | Railgun ammunition | Nymph can snipe from far outside normal fighter range. |
| 150mm Railgun Turret | Ships | 4,000 m | 6,000 | 3,000 | 1.5x | Railgun ammunition | Keep changing speed and heading. |
| Railgun75mm (fixed) | Ships | 8,000 m | 3,100 | 581 | 1.5x | 75 mm railgun ammunition | Keep changing speed and heading. |
| 75mm Railgun Turret | Ships | 3,000 m | 3,100 | 775 | 1.5x | 75 mm railgun ammunition | Keep changing speed and heading. |

*The 500mm Gun Turret is listed once, under Ballistic Cannon, since it's a conventional naval gun rather than a railgun or MAC, despite superficially similar naming.*

³ The MAC family's Low Power fire deals a flat 4x to shields directly (Mark II, Mark IV, Mark IX all share this). High Power fire's own hit is negligible — nearly all of its damage actually arrives through a secondary payload the round triggers on the way in, and that payload is what carries the real 5x. The practical effect is the same either way, but the 5x isn't on the round itself.

⁴ The Series 8 MAC breaks from the rest of the MAC family: its Low Power fire deals a flat 3x to shields directly, and its High Power fragment carries 4x — same mechanic as note 3, one multiplier tier lower.

⁵ Mark IX MAC's physical magazine holds three rounds, but its WeaponCore definition sets `ShotsInBurst=1` and reloads for about 60 seconds after each shot. Its sustained figure is therefore approximately 57,000 damage per 61-second fire/reload cycle.

## Guided missiles & torpedoes

These launchers are rated by payload and real launch cycle, not by continuous-fire DPS. Payload totals are upper bounds: fragments, shrapnel, and terminal warheads must all connect to realize the full figure.

All ordnance below targets ships (guided at grids); none are point-defense mounts. Every launch carries hit points, so enemy (or friendly) **point defense can shoot it down in flight** — the low-HP missiles (M-2, M-8, Archer sub-missiles at 1–3 HP) are cleared trivially, while torpedoes (M-1 26 HP), the Shiva (30 HP), and the Guardian drone (300 HP) survive longer. See [Shooting down ordnance](Ammo#shooting-down-ordnance).

| In-game weapon | Maximum range | Real payload per launch | Blast radius | Real cycle time | Notes |
|---|---:|---:|---:|---|---|
| M-1 Torpedo | 10,000 m | Up to ~1,000,000: 20 terminal warheads, each ~15,000 direct + 35,000 blast | 10 m per warhead | ~30 s between launches | Smart-guided primary and boost stage; terminal warheads are unguided and have no EWAR. vs Shields: 0.8x. |
| MA Derecho Missile Storm | 4,500 m | ~4,000 per missile; ~48,000/s while firing at ~12 shots/s | 5 m | Magazine fire followed by ~8.67 s reload when dry | Magazine size is not present in the source, so the firing-window rate is approximate and is not a stable long-run DPS figure. vs Shields: 1.5x. |
| M-8 Destroyer Launcher | 4,000 m | ~28,000 per missile; up to ~56,000 per two-missile burst | 5 m per fragment | ~15 s between bursts; two shots ~0.5 s apart | Each missile releases 14 unguided ~2,000-damage fragments. Accurate and Saturation rounds share this payload. vs Shields: 0.7x. |
| M-2 Destroyer Launcher | 2,000 m | Up to ~9,000: 18 terminal fragments × ~500 | 5 m per fragment | ~7 s between launches | Guided carrier; terminal fragments are unguided and have no EWAR. vs Shields: baseline. |
| Rocket Launcher | 1,000 m | 200 per rocket | Vanilla rocket splash | Fires continuously at 200 DPS-equivalent | Vanilla weapon, outside this ordnance audit; kept as a continuous rate since it doesn't share the reload-cycle behavior of the audited launchers. |
| M42 Archer Missile Pod — Explosive | 10,000 m | ~3,200 per missile; up to ~32,000 per 10-shot salvo | 6 m | 10 shots ~0.125 s apart (~1.25 s), then ~20 s reload | Smart-guided. vs Shields: baseline. |
| M42 Archer Missile Pod — Kinetic | 10,000 m | ~10,400 per missile; up to ~104,000 per salvo | 2 m final blast, plus direct hit and shrapnel | Same 10-shot/~20 s cadence | ~4,200 direct + 20 × ~300 shrapnel + ~200 blast; starts dumb-fire and becomes guided. vs Shields: baseline. |
| M58 Archer Missile Pod — Explosive | 10,000 m full-size; 7,500 m small-grid `_S` | Full-size: ~1,200 per missile/~12,000 per salvo; `_S`: ~700/~7,000 | 5 m full-size; 3 m `_S` | Same 10-shot/~20 s cadence | The grid-size difference is material. vs Shields: baseline. |
| M58 Archer Missile Pod — Kinetic | 10,000 m full-size; 7,500 m small-grid `_S` | Full-size: ~2,400 per missile/~24,000 per salvo; `_S`: ~1,120/~11,200 | `_S` includes a 1 m final blast | Same 10-shot/~20 s cadence | Full-size: ~1,400 direct + 10 × ~100 shrapnel. `_S`: ~800 direct + 10 × ~25 shrapnel + ~70 blast. vs Shields: baseline. |
| M-12 Swarmer | Unresolved | ~1,200 per missile; up to ~2,400 per two-shot burst | 4 m | Two shots ~0.125 s apart, then ~6 s reload | Smart-guided in both stages; no EWAR. vs Shields: 0.8x. |
| Shiva Missile Pod | 12,500 m | ~825,000 per missile | 50 m | ~120 s between launches | Guided nuclear torpedo. Detonation also triggers a genuine EMP field: 50,000,000 strength, 100 m radius, 900-tick duration. vs Shields: baseline. |
| CBU-R68 Moray System *(not currently used)* | 150 m detection radius (Smart mode); stationary (Fixed mode) | 7,500 per mine | 8 m | ~60 s between mine launches | Area-denial ordnance, not direct fire — not counted toward ship DPS totals. Fixed mode: stationary proximity mine, armed for up to 15 minutes. Smart mode: self-propelled 50 m/s tracker with a 75 m decloak radius. |

## Area & special

| In-game weapon | Targets | Maximum range | DPS each | vs Shields | Damage / ammunition | Practical counterplay |
|---|---|---:|---:|---:|---|---|
| EMP Turret | Ships (ineffective) | 750 m | negligible | 50x | Short-range ion beam. Its EWAR effect is disabled, so it does not disrupt shields or power as an EMP; it still deals a tiny amount of ordinary ion damage with a 50x shield multiplier. Genuine EMP fields exist on the Shiva missile and the 500mm Casaba chain. | Stay outside its very short range. |
| Armed warhead | Contact / proximity | Contact / proximity | Not rated | n/a | Area explosion | Do not linger beside crippled warhead-carrying hulls. |
| "-Classified- Point Defense" (EXOD Point Defense) *(not currently used; likely non-functional)* | n/a | n/a | Not rated | n/a | The block exists in its source mod but has no matching WeaponCore definition bound to it — every other weapon in that mod has one, this one doesn't. Likely inert/WIP. | Don't mount it expecting it to fire; verify in-game before relying on it. |

## Drones

| In-game weapon | Deployment cadence | Drone weapon | Drone firing pattern | Self-destruct hazard | Practical counterplay |
|---|---|---|---|---|---|
| Guardian AI Launcher | One persistent guided drone about every ~6.67 s | 720-damage beam; vs Shields: 20x | Rapid groups of up to 30 shots at up to 60 shots/s, then ~5 s between groups; repeats while the drone survives | ~10,000-damage blast in a 10 m radius on death or expiry | Treat this as a carrier/drone-bay mechanic, not launcher DPS. Suppress the carrier, track each independent drone, and give destroyed drones room to detonate. Each drone has **300 hit points** — sustained point defense or gunfire can shoot one down, but a single mount won't keep up with the launch cadence. |

---

## Reading this page

Weapon names are the ones shown in the in-game G-menu. Range, fire rate, and raw damage come from the weapon, ammo, and WeaponCore definitions. Mount arcs, aim, movement, falloff, target armor, block resistance, grid size, and incomplete fragment or blast contact can all reduce observed output.

**Nominal DPS** is a continuous-fire weapon's raw damage rate while actively firing; **Sustained DPS** is the real average over a fight after accounting for heat or burst-and-reload throttling. Where only one figure is shown, the weapon has no such throttle. Multi-barrel mounts have every firing point added together. Guided ordnance instead lists its real terminal payload and launch cycle, while drone bays describe deployment cadence and the deployed craft separately. See [WeaponCore](WeaponCore) for the mechanics behind range, DPS throttling, and how a weapon's real primary ammo is told apart from its impact effects, and [Ammo](Ammo) for what the ammunition types themselves mean.

Some weapons are marked **Unresolved** or **TBD** because their source data does not support a reliable calculation. Vanilla Gatling, Interior Turret, and Rocket Launcher figures are estimates; the unresolved vanilla Autocannon is left as TBD.

**A note on range.** The railgun family—Railgun250mm/150mm/75mm and their turreted versions—loses damage with distance, dropping to about half at maximum range. Discoball Laser AMS falls off even sooner, down to less than a third of its close-range damage at long range. The heavy gun turrets (300/400/500mm) and Heavy Bolter instead maintain their damage across their whole range. A heavy-railgun ship therefore hits hardest up close and delivers less damage at maximum range.

**A note on shields.** The "vs Shields" figures and the shield-condition mechanic described above both reflect this mod's default settings — see [Defense Shields](Defense-Shields) for the full mechanic. The underlying weapon and shield systems both support server-side override files that can change these values on a per-world basis, but those files live in a world's own save data, not in any mod's content — Cali-NPC ships provide no such override, so this page documents what an unmodified world will use.
