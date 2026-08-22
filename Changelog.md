[Home](Home)

# Changelog

Player-facing version history for Cali-NPC V3. This mirrors the Workshop changenote — for the full technical history (internal file names, validator details, design-review notes) see the mod's repository `CHANGELOG.md`.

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
