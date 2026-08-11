[Home](Home)

# Faction Relations

Cali-NPC V3 adds six playable-facing factions plus supporting factions, each with its own starting stance toward you. This page summarizes who starts hostile, who starts neutral, and how those stances can move. For how standing changes during play see [Reputation](Reputation); for trading with the neutral factions see [Trading](Trading).

## Starting stances

Every faction's default relation is set in the mod's faction definitions.

| Faction | Tag | Founder | Starts | Character |
|---|---|---|---|---|
| Void Walkers | VOID | Emptiness | Hostile | Nomadic predators that attack passers-by at will |
| Poseidon's Wrath | PRTH | Triton | Hostile | Religious zealots waging a holy war, with a redemption path |
| Gerry's Independent Republican Regiment | GIRR | Geraldine Shultz | Hostile | Paramilitary separatists annexing territory |
| Blackmoon Allied Security Services | BASS | Manny | Hostile | Private military contractor deploying automated sentinels |
| Golden Knights | GKNT | Ace Gold | Neutral | Fighter-police that hunt the Void and other threats |
| Enclave for Control of the Human Order | ECHO | Haxor Black | Neutral | AI-aligned merchants and trade stations |

Four factions (VOID, PRTH, GIRR, BASS) have a default relation of **Enemies** and will engage you on sight. Two factions (GKNT, ECHO) have a default relation of **Neutral** and explicitly start neutral toward players; they only turn hostile if you provoke them or your standing falls far enough.

## Supporting and background factions

- **ASTRA (Allied Astronautical)** — a neutral arms-dealing corporation named as BASS's financial backer. It is defined in the mod as flavour and supply-chain lore rather than as a combat faction you routinely fight.
- **Nobody / unowned** — a small number of objects spawn unowned. These are not a faction and are not gated by relation.

Each faction starts with a credit balance of 1,000,000, which backs the trade economy at neutral stations.

## How stances move

Starting stance is only the opening state. Two things shift it:

- **Your actions.** Attacking a faction's ships lowers your standing with it; assisting a faction (for example completing its distress calls) raises it. The mechanics, amounts, and thresholds are covered in [Reputation](Reputation).
- **Reputation gates.** Many encounters check your standing before they fire. A neutral faction can become hostile to you specifically once your reputation with it drops low enough, and a hostile faction like Poseidon's Wrath can be brought toward a workable standing through its redemption path.

## Relations between factions

All of the mod's NPC factions default to Enemies or Neutral toward other factions as well as toward players, so they are not allied with one another. This is why you will occasionally see NPC factions come into conflict, and it underlies GIRR's fielding of captured and converted hulls such as its Captured Cruiser. Golden Knights, as police, are written specifically to oppose the Void and other hostile entities.

## Turrets and neutrality

Neutral standing is mechanically meaningful, not just cosmetic. NPC turrets in this mod are configured at spawn not to target neutral players (see [Spawn Manipulations](Spawn-Manipulations)), so remaining neutral with ECHO or the Golden Knights genuinely keeps their turrets off you.

## Verification

Faction tags, founders, and default relations are read directly from `Data/Factions.sbc`. Stance-change behavior is summarized from the mod's reputation actions and gates; see [Reputation](Reputation) for the underlying values. Behavior is confirmed structurally, not by live playtesting.
