[Home](Home)

# Reputation

Your standing with each Cali-NPC faction is tracked as a reputation value, and much of the mod keys off it: whether a faction shoots you, whether its stations are safe to approach, whether allies respond to your distress, and whether some events fire at all. This page explains how reputation moves and what it gates. For starting stances see [Faction Relations](Faction-Relations); for trading at neutral stations see [Trading](Trading).

## The reputation scale

Space Engineers tracks faction reputation on a scale from **-1500 (fully hostile)** to **+1500 (allied)**, with a neutral band in the middle. Cali-NPC's gates are built around this scale: the mod uses floor and ceiling gates at -1500 and +1500 and intermediate thresholds in between. As a rule of thumb on the standard scale, standing at or below roughly -500 reads as hostile, the middle band is neutral, and high positive standing is friendly to allied.

## How reputation changes

The mod adjusts standing through trigger actions, in two ways.

### Losing standing by attacking

When you damage a faction's ships, an attacker-reputation action lowers your standing with that faction. Observed penalties:

- **-5** per hit event on many combat hulls (10 behaviors).
- **-100** on certain ships, a heavy single penalty (5 behaviors).
- **-1** small nudges (2 behaviors), and a small number of **+1** cases used for special bookkeeping.

Because these fire on damage, sustained attacks on a neutral faction drive your standing down quickly and can flip it hostile toward you.

### Gaining standing by helping

Completing or participating in the right events raises standing, usually in a defined radius (most commonly 10,000 m). Observed rewards:

- **+500** is the common large reward (24 uses), for meaningful assistance such as resolving a station distress call.
- **+200**, **+25**, **+20**, and **+1** appear for smaller contributions.
- A few **negative** area adjustments (**-50**, **-20**, **-1**) are used where an action should cost standing.

Area reputation changes target specific factions; in the mod these are weighted heavily toward **ECHO** and **Poseidon's Wrath** (16 each), with smaller use for **GIRR** and the **Golden Knights** (3 each).

## What reputation gates

Triggers use minimum and maximum reputation gates so events only fire for players in the right standing band. Examples of the gate values the mod uses:

- **Hostile-only events** gate with a maximum around **-500** (for example `MaxPlayerReputation:-501`, used 13 times), so they only trigger against players a faction already considers an enemy. Merchant panic and defensive responses sit here: a neutral trader calls for help against a deeply hostile player, not a neutral one.
- **Floor and ceiling gates** at **-1500** and **+1500** bound events to the very bottom or very top of the scale.
- **Intermediate thresholds** such as **150**, **900**, **1300**, and the **1499 / 1500** pair gate friendlier responses, so that assistance and ally behavior only appear once you have earned enough standing.

The practical effect: staying neutral keeps most factions passive, sinking to hostile unlocks their aggressive and distress responses against you, and climbing to high positive standing unlocks cooperative behavior.

## Redemption and allies

- **Poseidon's Wrath** starts hostile but is one of the factions most targeted by positive reputation changes, which is the mechanical basis of its redemption path: consistent positive interactions can move your standing out of the hostile band and change whether its commercial sites are safe to approach.
- **Golden Knights** are the ally-facing faction; positive standing is what brings their fighters in support rather than treating you as another target.

## Factions excluded from reputation rewards

Two factions are deliberately kept out of the reputation-loot economy as a design rule: the **Golden Knights** and **BASS** do not hand out reputation-linked loot rewards. Do not expect to farm standing rewards from them the way you can with the merchant factions. See [Loot and Salvage](Loot-and-Salvage).

## Verification

Reputation change amounts, radii, target factions, and the minimum and maximum reputation gate values are read directly from the mod's trigger and action definitions. The -1500 to +1500 scale and the neutral-band interpretation are Space Engineers' standard reputation model; the mod's gate values are consistent with it. Behavior is confirmed structurally, not by live playtesting.
