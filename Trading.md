[Home](Home)

# Trading

Two factions operate commercial stations: ECHO is neutral by default, while Poseidon's Wrath begins hostile and requires reputation recovery before its sites are safe. This page covers where trading happens, how the stores work, and what keeps a station safe to approach. For starting stances see [Faction Relations](Faction-Relations); for how standing shifts see [Reputation](Reputation).

## Who trades

The commercial factions field these sites:

- **ECHO** — Mandir and Port Royal stations. ECHO is neutral and tradeable by default.
- **Poseidon's Wrath** — the Zenith Trade Hub and The Crown. Poseidon's Wrath starts hostile, so its commercial sites only become approachable once your standing with the faction improves through its redemption path.

Each faction spawns with a credit balance of 1,000,000 to back its purchases.

## Trade-station variants

Several stations exist in two forms that can share the same visible hull:

- An **ordinary** encounter version.
- A dedicated **trade-station variant** (marked internally with a `-TS` tag) whose store blocks are initialized for player commerce.

The two are configured separately even where they look the same, so a station you can trade at is a specific trade variant, not simply any copy of that hull. Among the stations, Port Royal, the Zenith Trade Hub, and The Crown are armed; Mandir is unarmed but can still call defenders. All of them are static and persist differently from passing cargo traffic.

## How the stores work

The trade stations carry standard store blocks that are **initialized and stocked at spawn** rather than shipping a fixed, hand-authored price list. In the prefab files the store blocks start empty and are populated by the spawn system when the trade variant appears. As a result:

- Offers and orders are generated per spawn, so what a given station buys and sells is not a fixed catalogue.
- Store stock is commercial inventory, not a salvage guarantee. As [Loot and Salvage](Loot-and-Salvage) notes, trade-station inventory is commercial stock, not a guaranteed loot table.

If you want to raid rather than trade, remember that these are still faction grids: attacking them carries the reputation consequences described in [Reputation](Reputation), and armed stations will defend themselves and can summon fighters.

## Staying safe to trade

- **ECHO** is neutral from the start, so its stations are approachable unless you have driven your standing down by attacking ECHO ships.
- **Poseidon's Wrath** is hostile from the start. Its trade hub and The Crown only become a safe stop once reputation moves you out of the hostile band; until then, expect to be engaged.
- Because NPC turrets are set not to fire on neutral players (see [Spawn Manipulations](Spawn-Manipulations)), keeping neutral standing is what actually lets you dock and trade without being shot.

## Other grids with stores

A few non-station hulls also carry store blocks, including the ECHO Cargo Freighter and the standard Port Royal. These are not primary trade destinations the way the dedicated trade variants are, but they are why store infrastructure shows up on more than just the trade hubs.

## Verification

Trade-station identities, the ordinary-versus-trade split, and the empty-store-block-initialized-at-spawn behavior are read directly from the mod's prefab and encounter files. Faction credit balances come from `Data/Factions.sbc`. Behavior is confirmed structurally, not by live playtesting.
