[Home](Home)

# Spawning and Despawn

Encounters enter the world when their context and safety checks fit. Players see the result as traffic, a station signal, a random contact, a distress call, a patrol, or a boss announcement—not as a fixed list that is always active.

## What brings encounters in

The mod supports space cargo, atmospheric cargo, lunar cargo, random space encounters, planetary installations, and event-triggered arrivals. Many combat groups compare nearby player threat before selecting a light, medium, or heavy encounter. A few special encounters also consider nearby player count. Faction, location, and encounter type determine the candidates: a trade station does not arrive through the same circumstances as a fighter response.

Multi-ship fights can begin with a lead grid and add escorts afterward. This is why the first radar contact may not show the full roster. Triggered arrivals are placed around the active encounter with safety checks; ECHO fighter support, for example, has confirmed arrival bands ranging from **500 to 2,500 m** depending on the response.

## Threat scaling

Most combat groups do not spawn blindly. Before a group is selected, the mod measures the total **threat score** of players within range and only offers the group if your strength falls inside its band. This is the spawn-side counterpart to the [Danger Scale](Danger-Scale): the Danger Scale describes how hard a ship hits once it arrives, while threat scaling decides which tier of ship you are eligible to face in the first place.

The check is used on **215 spawn groups**, almost always measuring threat within **10,000 m** (`ThreatLevelCheckRange`). Each group sets a minimum and maximum threat score:

- **Minimum threat** determines how strong you must be before a group appears. Common floors are `-1` (no floor, always eligible), then 250, 500, 750, 1,000, 2,000, 2,500, and 5,000 for the heaviest groups.
- **Maximum threat** caps a group so it stops appearing once you outclass it. Common ceilings are `-1` (no ceiling), 249, 1,249, 1,999, 2,499, and 4,999.

Because groups tile these bands, a lightly armed player sees light traffic and skirmishers, while a player fielding a strong combat fleet becomes eligible for progressively heavier encounters and eventually the top-tier groups. A few special encounters also weigh nearby **player count** on top of threat.

## What changes at spawn

NPC grids can be renamed, recolored or tinted, and fitted with configured modules in place of selected armor blocks, making repeated encounters visually distinct. Cargo and loot containers can receive encounter-appropriate randomized contents. Trade encounters initialize their store blocks. These spawn-time presentation and loadout changes do not indicate a different hidden hull. Spawn-time outfitting also gives mobile combat and cargo ships an NPC-grade shield system. Stations instead use built-in defenses, and mid-fight reinforcement ships can occasionally arrive without the fitting.

Most encounter grids are destructible. Editability varies by encounter role; that setting is not a promise that every surviving block can be used as a normal player-built grid.

## Replenishment

Nearly all encounter groups—**422 of 430**—enable system replenishment. The eight exceptions are the unarmed mayday reward pods for ECHO and Poseidon's Wrath (the easy, medium, and expanded medium/hard reward pods for each). In gameplay terms, active combat grids restock their weapon systems so a long fight does not make them harmless merely by waiting out their first magazines. This applies to their operation as NPC encounters; the wiki does not treat their ammunition as a player reward.

## Departure and cleanup

Moving cargo, patrol, helper, and reinforcement grids can leave after their route, combat, jump, or encounter timer completes. Distance from active players and the end of an event can also make an abandoned encounter eligible for cleanup. A ship opening range may only be repositioning; a jump effect or vanished signal is the clearer sign of departure.

Stations and boss/event objectives use stronger persistence rules than ordinary traffic. The easy and medium Poseidon's Wrath mayday reward pods explicitly ignore ordinary cleanup, so those rewards persist rather than despawning under the usual rules. Boss and station logic can also keep important grids present until their event resolves. Some named combatants are configured not to despawn until destroyed. Because persistence belongs to the encounter variant as well as the visible hull, two copies of the same ship can follow different cleanup rules.

## What persists

Treat trade stations, installed stations, active bosses, and explicit destroy-to-complete objectives as persistent. Treat passing cargo, temporary escorts, fighter helpers, and completed-event leftovers as temporary unless the encounter demonstrates otherwise. Persistence does not mean invulnerability: these grids remain destructible unless the encounter itself says otherwise.
