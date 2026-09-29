[Home](Home)

# Spawning and Despawn

Encounters enter the world when their context and safety checks fit. Players see the result as traffic, a station signal, a random contact, a distress call, a patrol, or a boss announcement—not as a fixed list that is always active.

## What brings encounters in

The mod supports space cargo, atmospheric cargo, lunar cargo, random space encounters, planetary installations, and event-triggered arrivals. The payload contains 650 spawn groups. A few special encounters consider nearby player count. Faction, location, and encounter type determine the candidates: a trade station does not arrive through the same circumstances as a fighter response.

Multi-ship fights can begin with a lead grid and add escorts afterward. This is why the first radar contact may not show the full roster. Triggered arrivals are placed around the active encounter with safety checks; ECHO fighter support, for example, has confirmed arrival bands ranging from **500 to 2,500 m** depending on the response.

## Threat scaling

Many definitions retain minimum, maximum, and 10,000 m threat-score fields, but **all 650 current spawn groups set `UseThreatLevelCheck:false` or omit an enabled check**. Those stored bands therefore do not currently gate encounter selection. The [Danger Scale](Danger-Scale) ranks what spawned ships can do; it does not describe an active progression system. Player-count checks remain enabled on 62 groups and can still constrain those specific encounters.

## What changes at spawn

NPC grids can be renamed, recolored or tinted, and fitted with configured modules in place of selected armor blocks, making repeated encounters visually distinct. Cargo and loot containers can receive encounter-appropriate randomized contents. Trade encounters initialize their store blocks. These spawn-time presentation and loadout changes do not indicate a different hidden hull. Spawn-time outfitting also gives mobile combat and cargo ships an NPC-grade shield system. Stations instead use built-in defenses, and mid-fight reinforcement ships can occasionally arrive without the fitting.

Most encounter grids are destructible. Editability varies by encounter role; that setting is not a promise that every surviving block can be used as a normal player-built grid.

## Replenishment

Nearly all encounter groups—**642 of 650**—enable system replenishment. The eight exceptions are the unarmed mayday reward pods for ECHO and Poseidon's Wrath (the easy, medium, and expanded medium/hard reward pods for each). In gameplay terms, active combat grids restock their weapon systems so a long fight does not make them harmless merely by waiting out their first magazines. This applies to their operation as NPC encounters; the wiki does not treat their ammunition as a player reward.

## Departure and cleanup

Moving cargo, patrol, helper, and reinforcement grids can leave after their route, combat, jump, or encounter timer completes. Distance from active players and the end of an event can also make an abandoned encounter eligible for cleanup. A ship opening range may only be repositioning; a jump effect or vanished signal is the clearer sign of departure.

Stations and boss/event objectives use stronger persistence rules than ordinary traffic. The easy and medium Poseidon's Wrath mayday reward pods explicitly ignore ordinary cleanup, so those rewards persist rather than despawning under the usual rules. Boss and station logic can also keep important grids present until their event resolves. Some named combatants are configured not to despawn until destroyed. Because persistence belongs to the encounter variant as well as the visible hull, two copies of the same ship can follow different cleanup rules.

## What persists

Treat trade stations, installed stations, active bosses, and explicit destroy-to-complete objectives as persistent. Treat passing cargo, temporary escorts, fighter helpers, and completed-event leftovers as temporary unless the encounter demonstrates otherwise. Persistence does not mean invulnerability: these grids remain destructible unless the encounter itself says otherwise.
