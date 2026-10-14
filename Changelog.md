[Home](Home)

# Changelog

Player-facing version history for Cali-NPC V3. This mirrors the Workshop changenote — for the full technical history (internal file names, validator details, design-review notes) see the mod's repository `CHANGELOG.md`.

## 3.8.4 (2026-10-14)

**A new Poseidon's Wrath heavy gunship, and the Chordata trades its missiles for a MAC battery.**

- **NPC thrust boost now works.** NPC ships were set up to get much stronger thrust, but it never took effect and they flew on normal thrust. They now swap most of their thrusters for special NPC thrusters when they spawn, giving 24x to 32x thrust at almost no power cost, so they accelerate, brake, and dodge much harder. Armored, flat atmospheric, Prototech, and modded drives cannot be swapped and keep normal thrust. Swapped ion thrusters grind partly into scrap metal instead of thruster components, and swapped tiered thrusters give no Tech components (see [Spawn Manipulations](Spawn-Manipulations) and [Loot and Salvage](Loot-and-Salvage)), and they switch off on a captured ship.
- **More Tech in NPC cargo.** Every faction's Easy, Medium, and Hard cargo can now roll Exotic Tech (Tech8x), more in each higher band. Together with salvage, the Tech you can earn from each faction's ships is about 20% higher than before the thruster change (see [Loot and Salvage](Loot-and-Salvage)).
- New capital ship: the Poseidon's Wrath [Typhon](PRTH-Fleet#typhon), a heavy gunship with twelve 500mm turrets, 26 Gladius lasers, three Guardian beams, and two forward-fixed Series 8 MACs. It holds standoff range and turns its nose on you to fire the MACs, and it also carries Shiva and Archer missile pods and a 70-laser point-defense screen. It appears alone or with one escort, like the other Poseidon's Wrath capitals. S tier on the [Danger Scale](Danger-Scale): the highest burst damage in the fleet, but lower sustained output than the other S-tier ships. No jump drive; normal Poseidon's Wrath cargo, no elite loot.
- The Chordata was the main source of reported sim lag. Its missile and torpedo launchers have been removed.
- It now carries a nose battery of 26 Mark II MACs, plus its two Mark IX MACs, a Shiva launcher, and four Archer missile pods. Its Spicy Meatball and Crouching Tiger turrets are gone, so it has no point defense, and its flanks and rear are its weak side.
- Every MAC starts loaded and still restocks in combat. It still closes to about 900 m on attack runs, and the MACs fire when its nose is on you. It moves up to A tier on the [Danger Scale](Danger-Scale).
- Interior turrets on the Thunder Kraken, Captured Cruiser, and Chordata could only see 0.1 m and never fired. They now cover 400 m like the rest of the fleet.
- The Golden Knight Saber Heavy Fighter's four plasma cannons are now priced on the [Danger Scale](Danger-Scale) (it stays D tier).
- Prefab radio cleanup: every ship and station now has exactly one powered radio transmitter. BASS DroneCarrier-B and Sentinel-C, the ECHO stations' redundant beacons, and the ECHO Cargo Drone's missing antenna were fixed.

No other AI or spawn changes.

## 3.8.3 (2026-10-10)

**ECHO's stations grew teeth.**

All four ECHO stations (Mandir, Port Royal, and their trade-station variants) were rebuilt on a larger, heavily rearmed hull.

- Mandir was previously unarmed; it now carries the same point-defense screen as Port Royal: a bank of PDX lasers, Blister autocannons, a Nova plasma turret, and a ring of Discoball anti-missile lasers.
- Every version now runs a full shield system, including the trade variants that previously had none.
- They still do not maneuver or chase you, but closing on one is no longer free, and hostile action can still call in defenders.
- The rebuilt hulls are dense salvage, carrying far more Tiered-Tech reactors, batteries, and jump drives than before. Both stations move up to C tier on the Danger Scale.

No other balance, AI, or spawn changes.

## 3.8.2 (2026-10-02)

**Optional, server-controlled Combat Phase support.**

- Every encounter is now classified for Modular Encounters Systems' Combat Phase system. When a server operator enables it, attackers spawn only during Combat windows and passive content (stations and distress sites) only during Peace windows, so servers get alternating pressure and recovery periods instead of constant threat. Reinforcement and mayday waves are exempt so scripted call-ins always complete.
- This does nothing on its own. It activates only if your server operator turns on the Combat Phase system in the Modular Encounters Systems config. With it off (the default), the mod behaves exactly like 3.8.1: no spawn, AI, or balance change.
- Operators get a ready-made pair of server config tiers, a relaxed and a standard spawn-rate tier, distributed separately.

## 3.8.1 (2026-10-02)

**Encounter spawn de-duplication.**

- Fixed mobile fleet and combat encounters spawning far more often than intended. 168 spawngroups had been registered with two spawn systems at once (both Space Cargo Ship and Random Encounter), letting the same groups appear through two pipelines, which was the cause of the relentless back-to-back spawns reported while hunting cargo ships.
- Each affected group now uses a single system (Space Cargo Ship), matching the mod's convention: mobile fleets spawn as cargo ships, while static stations and installations stay as random encounters. Affected encounters are now transient, travelling through and despawning instead of lingering.
- Stations and other fixed encounters are unchanged. No combat balance changes: AI, weapons, shields, threat tiers, reinforcements, and boss calls are identical.

## 3.8.0 (2026-09-28)

**Harry's Fleet Expansion plus a full combat-behavior overhaul.**

**Current-payload follow-up.** Post-release testing removed the Vulture class and spiral autopilot because affected ships could fail to recover from the spiral. Chordata now uses HorseFighter; Mahi, standalone Stingray, and Lion Fish use Horsefly, with Mahi and Lion Fish on the 2,000–2,250 m standoff profile. Low-hull escalation now switches to HorseFighter. Normal target selection now prioritizes player-controlled grids and then the highest-value intact target. Timer-trigger fire actions and formation spacing were also cleaned up. Station mayday alive checks now use a directed 30 km handshake, preventing later waves from stacking while surviving attackers fight outside the old 12 km radius. A final full-chain audit found no recursive or unbounded spawn route and corrected two GIRR Class-A probe triggers whose incomplete cooldown range could collapse to 1 ms.

**New ships.** Fifteen new hulls from Madeliefjejsaw (Dirty Harry) across every faction, including new Poseidon's Wrath capitals (Aetos Dios, Apollo, Artemis), a VOID railgun heavy (Lion Fish), new GIRR convoy raiders (Captured Roacher, Modified Scout, Modified Tanker), a GKNT gunboat (Patrol Gunboat D), new ECHO freighters and a Luxury Yacht, and a BASS command ship (AI-Overlord), a Sentinel Factory support platform, and new Sentinel-A and Sentinel-B hulls. DroneCarrier-B and Sentinel-C were refit. See each faction's fleet page.

**Combat feels alive again.** NPCs stopped parking in front of you. Most ships were moved off the standoff "Hunter" behavior (about 100 down to 39) and back onto active attack-run movement, so ships now close in, weave, and make real passes at their proper range.

- New evasive moves: ships barrel-roll and yaw hard to throw off your aim under fire.
- Some VOID aliens initially gained the Vulture circle-and-spiral behavior in 3.8.0; the current-payload follow-up above removed it after live recovery failures.
- Wounded ships can escalate into a more aggressive attack. The old boss "enrage" was removed — MRC07, Kraken, and Leviathan are aggressive from the opening now.
- Ramming is no longer a BASS-only move; a few other factions will try it too.
- Behaviors are spread across the fleet, so encounters vary instead of every ship acting the same.

**New: call in the boss.** Pick on the wrong little ship and it might tattle. Rarely (about a 10% chance when attacked), a weak low-tier ship you attack will taunt you and call in its faction's full top-tier boss encounter — reinforcements and waves included. You have been warned.

**Encounters.**

- The fifteen new hulls were wired into a large batch of new encounter formations — single-ship and mixed-escort combinations — so the fleet fields far more variety.
- Duplicate encounter variants were cleaned up; each faction's overall spawn share was held steady while the variety within it went up.
- Fixed a Poseidon's Wrath mayday that was spawning a stationary trade station (Mandir) as an attacker; the Hard-wave finale now uses the mobile Cargo Freighter B and Cargo Freighter B-2 instead.

**Heads up:** this release passes full static validation but has not been live-playtested yet. Feedback welcome.

## 3.7.9 (2026-09-19)

**GIRR Modified Battleship encounters.**

- The GIRR Modified Battleship now appears as its own primary encounter. It arrives in escorted standalone formations (never solo), with a Vanguard variant that calls a one-time reinforcement wing when engaged. It also remains the finite, one-time heavy reinforcement a Captured Cruiser can call in — not respawned if destroyed.

## 3.7.8 (2026-09-19)

**Spawn-frequency rebalance.**

- Evened out how often each faction shows up. Some factions (BASS most of all) were over-represented in the shared spawn draw because their formations carried heavier selection weights. Every encounter SpawnGroup's frequency was flattened so factions appear at more consistent rates. Loot-container frequencies were deliberately left untouched, so this changes *who* you meet, not *what* they drop.

## 3.7.7 (2026-09-16)

- NPC target acquisition now reaches 20 km, matching the long-range beacons and antennas across the fleet. The 1 m markers are excluded; physical weapon ranges are unchanged.
- Hunter behaviors now explicitly allow 30 seconds after losing a target before returning toward despawn, addressing the ignored fallback timeout.
- Weapon settings now use active shared profiles. Removed ignored inline settings while preserving the existing effective defaults.
- Corrected one Archer launcher on the VOID Hunter from Manual to Auto control and invalidated its stale prefab cache.
- Added an experimental barrage-fire trial to one Hoplon reinforcement route. Other Hoplon routes retain their existing weapon settings.

A follow-up source audit corrected several long-standing configuration mismatches:

- **Golden Knight fighters fly their intended attack runs again.** The Swallow Light Fighter and Patrol Gunboat C were closing to almost point-blank because their configured 3,500 m space / 2,500 m planetary strike distances were being ignored; those distances now sit on the profile the game actually reads.
- **Cargo loot lands where it should.** Six ships — the GIRR Garbage Dump and Modified Surveyor, and Poseidon's Bird Of Prey, Eradicator, Minotaur, and Xiphos — had unnamed cargo holds that made the loot system skip them; their containers are now named and matched, and the Garbage Dump also stocks its locker room and weapon rack. Four ships that were assigned loot but had nowhere to put it — the PRTH Bulk Freighter and Hoplon, and the VOID Mahi and Stingray — each gained a small cargo container to hold it.
- **Spawners are ready when they should be.** Every spawn point carried an ignored "start ready" flag, so some early-session encounters — the GIRR probe traps and the Golden Knight protected escort among them — could sit on cooldown past their cue. Their initial cooldowns are cleared so they trigger on time. Per-encounter ship caps are unchanged.
- **Removed dead firing hardware.** A batch of obsolete "shoot" timers and toolbar actions that no longer did anything — an armor-blocked timer on the GIRR Modified Cargo Hauler, the Thunder Kraken's reference to a weapon group that doesn't exist, and hundreds of inert firing slots on the Kraken and Leviathan — were stripped, along with four shared firing triggers wired to timers that weren't there. This is cleanup only; WeaponCore automatic fire, the path these ships actually use, is unchanged.

Loot and encounter rewards received a complete rebuild:

- **Cargo now scales with danger.** All six factions use threat-banded ship cargo instead of one broad reward pool, so harder fleets consistently carry better salvage while keeping their faction flavor.
- **Ship storage has distinct roles.** GIRR, VOID, and ECHO now separate general cargo, personal lockers, and armories. Armories contain weapons with matching ammunition rather than unrelated component loot.
- **Natural elite encounters have a real jackpot.** The MRC07, Captured Cruiser, Trident, and Chordata each carry a designated elite reward container. Rare chase technology is confined to those natural elite encounters and the hardest ECHO/PRTH station-mayday completion crates.
- **Reinforcement farming is controlled.** Ships called as backup receive strong cargo appropriate to the fight, but no chase technology or jackpot-credit rolls—even when the arriving hull is normally an elite ship.
- **Loot reaches the intended containers.** Delivery was checked across 1,035 spawn/ship combinations, covering named holds, lockers, armories, and safe cargo fallbacks.

**Known limitations:** Not live-playtested. Static validation passes, including the loot-reference and prefab checks, but runtime loot rolls remain unverified. The known MES/WeaponCore firing latch remains unresolved; this is not a complete fleet-wide no-fire fix. Initial coverage is for fresh spawns, and migration of existing NPCs is unverified.

## 3.7.6 (2026-08-24)

**Reinforcements stop at reinforcements.**

- **Fixed runaway reinforcement chains** that could turn one encounter into a screen full of active warships. Ships arriving as backup now fight without calling another fleet behind them.
- **Every reinforcement call now brings help only once.** A missed carrier or escort response can no longer keep producing replacement ships indefinitely.
- **Every individual formation is capped at five ships.** Three oversized mayday formations were trimmed to fit that ceiling.
- **Trident encounters now begin with the Trident alone.** It can deploy four escorts for a five-ship Trident battle, but the old bundled Hoplon and Thunderbolt and the separate armor-breach reserve no longer stack on top. The Trident remains boss-restricted, so another Trident cannot normally spawn inside its boss exclusion area.
- **Golden Knight response gunboats no longer escalate the response themselves.** Dedicated backup variants keep their combat, protection, radio, and jump behavior without calling further reinforcements.

This limit governs each encounter definition and its reinforcement branches. Separate MES encounters can still independently travel into the same area after spawning.

## 3.7.2 (2026-08-21)

**NPC ships now actually fight — a fleet-wide combat-AI fix.**

- **Ships take up their intended fighting stance again.** Many hulls would hang back at range, slowly spin or drift, and never bring their guns to bear — effectively ignoring you. Each ship's combat positioning orders (whether to hold at range or close and brawl) were being silently ignored on roughly 140 ships. Fixed across all six factions:
  - **Standoff ships** — the Kraken, Leviathan, and the long-gun hulls of every faction — now close to their proper range, hold it, and turn to face you so their weapons actually fire.
  - **Brawlers** — the Chordata, Wraith, the Stingbaby escorts and their kin — push in to close range and knife-fight instead of loitering out of reach.
- **Two hulls re-tuned to match their guns.** The [Modified Cargo Hauler](GIRR-Fleet#modified-cargo-hauler) (a Blister-heavy brawler) and VOID's [Hunter](VOID-Fleet#hunter) (a close-range autocannon platform) now close to knife-fight range where their short-range main batteries actually fire, instead of standing off where most of their guns fell silent.

Expect encounters to be noticeably more aggressive — and to actually shoot back.


## 3.7.1 (2026-08-19)

**Thirteen ships across the factions, two new reinforcement mechanics, and an ECHO mayday fix.**

- **Critical load fix.** The initial 3.7.0 build could fail to load and skip the entire mod (dedicated servers stuck at boot). Fixed — everything below is included and working.

- **Blackmoon fields the [DroneCarrier-B](BASS-Fleet#dronecarrier-b).** A carrier that launches Sentinel escort waves as the fight escalates — a light pair when you close in, then heavier wings as it takes damage. It arrives alongside four new Sentinel patrol variants: the [Sentinel-C](BASS-Fleet#sentinel-c) and [-D](BASS-Fleet#sentinel-d), the all-energy [Sentinel-E](BASS-Fleet#sentinel-e) shieldbreaker, and the railgun-armed [Sentinel-F](BASS-Fleet#sentinel-f).
- **Gerry's Regiment fields the [Modified Battleship](GIRR-Fleet#modified-battleship).** A capital-scale warship the Regiment calls in as heavy reinforcement when one of its cruisers is pushed hard — it arrives once, and if you destroy it, it stays dead.
- **The Golden Knights add three [Patrol Gunboats](GKNT-Fleet#patrol-gunboat-a).** Gunboats A, B, and C now jump into Golden Knight helper and scramble responses alongside the Saber and Swallow fighters.
- **Poseidon's Wrath fields the [Xiphos](PRTH-Fleet#xiphos).** A mixed-battery skirmisher that holds at range behind its heavy turrets. The [Bird Of Prey](PRTH-Fleet#bird-of-prey) and [Eradicator](PRTH-Fleet#eradicator) return with heavier refits, and the [Sword of Justice](GKNT-Fleet#the-sword-of-justice) has been rebuilt.

- **Fixed: ECHO station maydays spawned every wave at once.** When you lured a VOID assault away from the ECHO station it was attacking, the station lost track of the attackers and dumped all remaining waves back-to-back. Waves now hold until the current one is genuinely cleared.
- **Fixed: a rare crash when destroying a faction ship** (carried over from the 3.6.1 hotfix, which never shipped on its own). The reputation penalty for finishing a kill could rarely crash the game; that extra hit was removed. Attacking faction ships still costs you standing.
- **Cleanup:** BASS Sentinel distress waves no longer occasionally arrive doubled-up, NPC main flight-control blocks were tidied, and some dead behavior code was removed.

**Credits:** the new ship blueprints are by **Madeliefjejsaw (aka Dirty Harry)**.


## 3.6.1 Hotfix (2026-08-14)

- **Fixed a rare crash.** Destroying a faction's ship could, in rare cases, crash the game as its reputation penalty was applied. Attacking faction ships still costs you standing with them — only the extra one-time hit for finishing the kill was removed.


## 3.6.1 (2026-08-13)

**Two energy shieldbreakers join the fight.**

- **Gerry's Regiment fields the [Modified Surveyor](GIRR-Fleet#modified-surveyor).** A survey hull rebuilt into an all-energy cruiser that strips shields fast, riding as anti-shield support for the Regiment's warships — break the shieldbreaker screening a warship and that warship is suddenly a lot more exposed.
- **Poseidon's Wrath fields the [Minotaur](PRTH-Fleet#minotaur).** A heavy shieldbreaker that anchors Poseidon's Wrath strike groups. The [Trident](Reinforcements-and-Specialty-Encounters) also calls it in as a maintained heavy escort — destroy it and another redeploys for as long as the Trident lives.

**Credits:** the Modified Surveyor and Minotaur blueprints are by **Madeliefjejsaw (aka Dirty Harry)**.


## 3.6.0 (2026-08-12)

**New ships across the factions, and the Thunder Kraken returns.**

- **Two new hunters in Void Walker space.** The [Horror](VOID-Fleet#horror) is a cruiser-weight hunter that fights from range with twin Guardian beams and paired Gladius lasers. The [Wraith](VOID-Fleet#wraith) is the opposite: a fast, close-range screen of point-defense lasers that intercepts your missiles while it swarms, usually shielding a bigger Void hull or hunting in pairs.
- **Two new Poseidon's Wrath gunships.** The [Bird Of Prey](PRTH-Fleet#bird-of-prey) is an autocannon gunship with a heavy MAC, and rarely travels alone. The [Eradicator](PRTH-Fleet#eradicator) closes and grinds: autocannons backed by anti-missile fire that strips your ordnance before it lands. Both travel in mixed strike groups.
- **A junk heavy for Gerry's Regiment.** The [Garbage Dump](GIRR-Fleet#garbage-dump) is a scavenged wreck welded into a warship, and it's tougher than it looks — it rides mid-convoy as a heavy, and for a junk hull it carries an outsized nuclear-torpedo battery.
- **The Thunder Kraken is back on its own hull.** For a while the Void Walkers' [ThunderKraken](VOID-Fleet#thunderkraken) had been riding the standard Kraken's body; it's its own energy-and-railgun warship again, carrying twin long-range Guardian beams and heavy laser point-defense, and it now brawls at close-to-mid range instead of lurking at extreme distance. It turns up where it always did: as a Void boss wave, and as the Hard-difficulty finale of Enclave and Poseidon's Wrath station defenses.
- **The Sword of Justice hits harder.** The Golden Knights' [flagship](GKNT-Fleet#the-sword-of-justice) got a heavier refit — more large-caliber turrets, railguns, and missile and ordnance mounts — moving it up to B tier. Earn enough Golden Knights standing to see it ride to your rescue.
- **More scripted station battles, for any ship.** Passive trade stations now turn up less often, and the multi-wave [station maydays](Station-Maydays) turn up more often — and they are no longer gated by your combat strength, so any difficulty, including the five-wave Hard battles, can appear regardless of how well-armed you are.
- **Golden Knights fly right.** Golden Knights ships had been using the wrong engine-and-gyro tuning, and their reinforcements had none at all; they now use their own, so patrols and escorts maneuver the way they're meant to.

**Credits:** the new ship blueprints in this release — Horror, Wraith, Bird Of Prey, Eradicator, Garbage Dump, and the refit Sword of Justice — are by **Madeliefjejsaw (aka Dirty Harry)**.

## 3.5.0 (2026-08-11)

**Disabled ships behave, and station maydays no longer stall.**

- **Disabled ships come to a stop.** When an NPC ship is knocked out of action, it now kills its spin and thrust and switches on dampeners instead of cartwheeling at full speed or drifting off into deep space. This now covers nearly every ship in the mod — swarm fighters, cargo haulers, patrols, and capital hulls — where before only a handful of heavy warships did it. See [Combat Behaviors](Combat-Behaviors#disabled-ships).
- **Station mayday waves resolve faster.** A crippled attacker that has lost all of its weapons now stops counting toward a wave, so a disarmed straggler drifting out of reach no longer holds up the next wave. The time-based failsafe stays on as a backstop. See [Station Maydays](Station-Maydays#clearing-waves-and-rewards).
- **Stuck-looking lulls are explained.** If a wave ever drags, the station now announces the time remaining until it auto-advances — matched to the encounter's difficulty — so a quiet moment reads as "hold the line," not "broken."
- **Safety switch.** The whole disabled-ship system can be switched off mod-wide from a single value, in case a server ever hits a rare Modular Encounters Systems crash tied to ships being destroyed. On by default.

## 3.4.1 (2026-08-10)

**Station mayday fixes.**

- Defended stations now spawn with working shields. A station calling for help was arriving effectively unshielded against fully shielded attackers and could be shredded almost immediately; it now holds the line long enough for the fight to matter.
- Fixed mayday waves stalling on debris. Wreckage from a destroyed attacker could keep answering the station's "still fighting?" check and freeze wave progression; a per-encounter failsafe timer now forces the defense forward if a wave can't otherwise resolve.

## 3.4.0 (2026-08-08)

**Persistent boss escorts + a mod-wide fixed-weapon fix.**

- Every capital boss — Void Walkers' Kraken, ThunderKraken, and Leviathan; Poseidon's Wrath's Trident; Gerry's Regiment's MRC07 — now maintains a live escort of two aggressive shield-breakers plus one anti-missile screen frigate, respawning indefinitely until the boss itself is destroyed. Expect a steady stream of replacements, with the boss calling out each one.
- Fixed a mod-wide problem where many ships' fixed-mount weapons never fired. Hulls built around forward-facing MACs and railguns now actually bring them to bear.
- Folded in the staged "3.3.2" tweaks: heavier boss reinforcement calls, and more variety in the Void Walkers' scream broadcasts.

## 3.3.2 (2026-08-06)

**Heavier boss reinforcements.**

- Void Walkers' Kraken now calls in a full-strength Lamprey instead of the lighter Lamprey B when it is brought under heavy fire.
- The ThunderKraken now calls in two full-strength Lampreys, in place of two Lamprey B, after an armor breach.
- The Leviathan's armor-breach reserve now brings a Chordata alongside its Mahi and Lamprey B escort.
- Gerry's Independent Republican Regiment's MRC07 flagship now calls in a Captured Cruiser as backup, in place of the lighter Merchant.
- Added more variety to the Void Walkers' ambient scream broadcasts, which previously reused only a couple of clips.

## 3.3.1 (2026-08-02)

**Expanded Station Maydays.** PRTH and ECHO station maydays are now a complete, threat-scaled, multi-faction encounter family. Full attacker matrix, wave manifests, and rewards: [Station Maydays](Station-Maydays).

*Historical release note: the threat gates described below were later disabled. The current behavior is documented on [Spawning and Despawn](Spawning-and-Despawn) and [Station Maydays](Station-Maydays).*

- PRTH and ECHO stations can now come under attack from VOID, GIRR, BASS, or the opposing PRTH/ECHO faction — not just Void Walkers.
- Difficulty is chosen from your threat within 10 km: Easy at 1,000–1,999, Medium at 2,000–4,999, and Hard at 5,000+. Easy runs 3 waves; Medium and Hard run 5, with larger, higher-tier formations.
- Faction escalation is explicit: VOID Medium culminates in a Kraken and VOID Hard escalates through Kraken, ThunderKraken, and Leviathan on waves 3–5; PRTH builds to Trident-led waves; GIRR to MRC07-led waves; BASS to dense Sentinel-G/Sentinel-M networks; ECHO to static Mandir siege platforms with mobile escorts.
- Golden Knights are intentionally not an aggressor, in keeping with their police/protection role; their protection and support mechanics are unchanged.
- **ThunderKraken and Leviathan gained full carrier systems** instead of one-shot behavior. ThunderKraken runs two independent StingBro replacement bays and calls 2 Lamprey B after an armor breach. Leviathan runs two independent paired Stingray/Chordata wings and calls 1 Mahi plus 2 Lamprey B after an armor breach.
- Native reinforcement mechanics (PRTH, GIRR, BASS, ECHO, GKNT-support, and the VOID carriers) now count toward wave completion — a wave stays open while any survivor it launched or called in is still alive.
- Station sensor chatter names the actual incoming ships and quantities in every wave.
- Medium and Hard maydays pay from their own scaled reward pools — component ranges scaled up from the station's existing Medium ranges, plus credits and assistance kits — rather than stacking on the old loot; Easy keeps its existing pool.
- ECHO assault ships engage you for the encounter without changing ECHO's normal global Neutral standing. Nearby maydays and boss carriers are kept isolated so they don't interfere with each other's wave checks.

## 3.2.2 (2026-07-22)

- Fixed 13 ships holding position farther from their target than their own weapons could reach, meaning part (or in a few cases, nearly all) of their armament never fired: Void Walkers' Leviathan, Chordata, ThunderKraken, Hunter, StingBro, Urchin B, Urchin S, and Mahi; Gerry's Independent Republican Regiment's Modified Miner and a Modified Merchant reinforcement variant; Poseidon's Wrath's Hoplon; and Blackmoon Security's Sentinel-M.
- Several of these now close to a much shorter, more aggressive range so their full weapon loadout contributes — expect Leviathan, Chordata, and Sentinel-M in particular to fight noticeably closer and more aggressively than before.

## 3.2.1 (2026-07-21)

- Blackmoon Security's Sentinels can now talk: terse, cold status callouts when they spot you, take damage, call in help through their Distress Network, or stand watch — matching their mercenary-machine feel, with new sound effects to match.
- Golden Knights patrols and their new flagship now have their own combat radio chatter, separate from the civilians they rescue: dispatch-style calls when they engage, take damage, or scramble reinforcements, plus a proper command voice for the Sword of Justice directing the fight.
- Golden Knights' VIP-escort patrols now announce when they take up escort position, when the ship they're protecting comes under attack, and when the job's done.
- Enclave's Scarab escort ship, previously silent, now has full combat chatter matching the rest of Enclave's fleet.
- Void Walkers' ThunderKraken and the small Stingbaby/StingBro escorts now join the ambient Void scream broadcasts other Void ships already had.
- Added new sound effects to existing Gerry's Independent Republican Regiment and Poseidon's Wrath chatter (jump drives, engaging enemies, territorial warnings, fighter launches) that previously played silently.
- Fixed a bug where two Void Walker bosses (Kraken, Leviathan, or the ThunderKraken variant) could spawn near each other at the same time — they now properly avoid stacking, same as other factions' flagships.
- Fixed the same stacking issue for Golden Knights' new flagship, The Sword of Justice.
- Gerry's Independent Republican Regiment's MRC07 cruiser now follows the same boss-encounter spacing rules as other factions' flagships.
- Blackmoon Security's jetpack-suppression field — previously non-functional — now actually works as intended.

## 3.2.0 (2026-07-21)

- Nearly doubled the mod's total encounter roster (148 to 209 across the six factions) by filling in missing formation variants using only ships you've already met — more variety in what you run into, no new threats added to the existing five hostile factions.
- Golden Knights patrols now call for backup when attacked: a damaged patrol can scramble nearby fighters, and if that's not enough, GKNT will pull in Poseidon's Wrath or Enclave allies to help. Golden Knights also now show up naturally escorting Enclave cargo runs and flying joint patrols with Poseidon's Wrath.
- Golden Knights' reputation ladder (their friendly-helper system) got wider: high standing can now summon a combined-arms response, and the very top of the ladder has a rare chance to send their new flagship to your aid.
- Blackmoon Security's Sentinel patrols now escalate when provoked: attacking one can draw a second Sentinel-G, then a pair of them, and eventually Golden Knight reinforcements against Blackmoon. New larger Sentinel formations added.
- New Golden Knights flagship: **The Sword of Justice**. A heavily armored capital-class ship carrying railguns, plasma turrets, lasers, guided missiles, and a jump drive. Appears rarely as a deep-space boss encounter, or as an extremely rare top-tier Golden Knights reputation reward.

## 3.1.4 (2026-07-20)

- Every mobile NPC combat and cargo ship now spawns with an energy shield. Roughly 30 encounter types that previously arrived shieldless are covered, including fighters, sentinels, swarms, mayday waves, and reinforcements. Stations are unchanged.
- Ships no longer spawn with missing weapons: 67 ghost blocks that silently vanished at spawn were fixed or replaced with working guns, and 10 empty mounts on the Scarab, Urchin B, and Swallow were re-armed.
- 79 vanilla turrets that were effectively decorative because their aiming range was stuck at 0.1 m now aim properly, including interior defense turrets across 17 ships and the Saber's gatlings.
- Boss encounters are now properly gated so multiple bosses cannot stack. The Boss Encounter no longer spawns two Krakens on top of each other, and the ThunderKraken variant is now actually used as a new heavy standoff threat.
- All Poseidon's Wrath faction stations are now destructible; they were invulnerable by mistake.
- 14 combat and reinforcement groups that could never despawn now clean up normally after fights.
- Timer-driven weapon systems on 4 ships now actually fire, and silent chat callouts were restored on 5 ships.
- Faction-screen text now uses the Blackmoon name consistently and includes several typo fixes.
- Housekeeping: removed internal dead code, corrected Urchin loot-container names, and completed miscellaneous audit fixes.

## 3.1.3 (2026-07-15)

- Multi-ship encounters now spawn with at least 500 m between ships. An audit found 58 of 104 formations spawning too close — several with ships overlapping or inside each other's shield bubbles, and six spawning ships at the exact same coordinates (guaranteed collisions). Formations keep their shapes, just spread to safe distances.
- Trident gyroscope bank halved (183 to 92) — more sim-speed relief on the biggest ship. Turning ability is unchanged; the removed gyros were verified non-structural.

## 3.1.2 (2026-07-15)

- Trident encounters no longer wreck sim speed. Two fixes: the Trident and its Hoplon escort were launching full-size Thunderbolt gunships that never despawned — up to 8 permanent extra warships piling into every encounter and lingering in the world afterward. They now launch their intended Nymph fighters instead, which clean up normally.
- Trident point-defense bank trimmed from 56 to 18 PDX turrets, spread evenly so every hull face keeps anti-missile cover. Its torpedoes, railguns, EMPs and heavy guns are untouched — still the hardest-hitting Poseidon's Wrath ship, now far cheaper to simulate.

## 3.1.1 (2026-07-10)

- Restored the GIRR lead-ship target-detection callout sound.
- Removed spurious error-log spam that appeared each time a GIRR heavy hauler spawned.

## 3.1.0 (2026-07-10)

- GIRR Modified Miner now maneuvers under AI control (added ion thrust covering all six directions).
- Prebuilt prefab caches now ship with the mod — no more one-time build hitch the first time each ship spawns.

## 3.0.9 (2026-07-10)

- World speed limit raised to 400 m/s for both small and large grids.
- All NPC autopilot speeds rescaled to stay competitive at the new ceiling.

## 3.0.8 (2026-07-06)

- GIRR and Poseidon's Wrath Nymph cargo containers now drop loot (a naming mismatch had been silently preventing it).

## 3.0.7 (2026-07-06)

- Kraken MAC cannons now fire.
- Urchin B and Urchin S weapon fixes restoring their DPS.
- VOID spawn frequency rebalanced.

## 3.0.6 and earlier (2026-06-27 – 2026-07-05)

Comprehensive V3 overhaul and early stabilization patches: faction reputation and neutrality fixes (Golden Knights and Enclave start neutral), station AI fixes, reinforcement/escort signal fixes across every faction, and numerous spawn-condition corrections that had been silently preventing encounters from appearing at all. Full detail in the repository `CHANGELOG.md`.

---

The unmodified classic version (Roach 2.1.1 and earlier) is archived separately: [Workshop item 3753253509](https://steamcommunity.com/sharedfiles/filedetails/?id=3753253509).
