[Home](Home)

# Encounters

The mod uses 650 spawn groups across several encounter shapes. What appears depends on location, encounter context, reputation, player count in a few special cases, and the encounter budget available in the world. Stored threat-score bands remain in many definitions, but their checks are disabled in the current payload.

## Cargo ships

Cargo encounters are moving traffic rather than patrols. ECHO freighters and small cargo ships are neutral merchants; Poseidon's Wrath and GIRR also field cargo-hull encounters. The documented fleets use space cargo lanes, and some Poseidon's Wrath or GIRR groups also qualify as random deep-space encounters. Easy and medium versions can add escorts or stronger response behavior. ECHO ships under hostile attack broadcast for help; a confirmed response brings Golden Knight fighters, while some calls receive no available support.

## Patrols and random encounters

Patrols are combat formations or roaming single ships. VOID and GIRR tend to turn them into direct fights; Poseidon's Wrath combines standoff hulls and closing escorts; Golden Knights patrol as neutral fighters; BASS formations behave like defended sentinel groups. Random space encounters can also be stations or traps rather than moving fleets.

The 3.8.0 Harry expansion widened this set considerably. Fifteen new hulls were added across every faction — including new Poseidon's Wrath capital-class ships (Aetos Dios, Apollo, Artemis), a VOID railgun heavy (Lion Fish), a BASS command ship and Sentinel Factory, new GIRR convoy hulls, a GKNT gunboat, and new ECHO freighters and a Luxury Yacht — and a large batch of new encounter formations was added to field them in varied single-ship and mixed-escort combinations. At the same time, defunct duplicate encounter variants were collapsed, and the spawn weighting was set so that each faction's overall share of encounters stays roughly the same as before while the *variety* within that share goes up. See each faction's fleet page for the new hulls.

## Station encounters and trade stations

ECHO fields Mandir and Port Royal; Poseidon's Wrath fields Zenith Trade Hub and The Crown. Dedicated trade-station variants initialize stores for player commerce. Stations are static and persist differently from passing cargo. Port Royal, Zenith, and The Crown are armed; Mandir is unarmed but can still call defenders. ECHO begins neutral, while Poseidon's Wrath begins hostile; reputation can change whether their commercial sites are safe to approach. As of 3.6.0 these passive trade stations were made less common, to leave more room for the scripted [station maydays](#mayday-distress-events) below.

## Mayday distress events

A mayday is an invitation, not a forced mission. Answering it means traveling to the distress area and deciding whether to defend the victim. Ignoring a mayday simply leaves the event to resolve or clean up under its own rules; it does not impose a documented direct reputation penalty.

**Station maydays** are the largest form: a PRTH or ECHO station under assault broadcasts for help, and you fight off a series of attack waves for a loot payout. A PRTH station can be hit by VOID, ECHO, GIRR, or BASS; an ECHO station by VOID, PRTH, GIRR, or BASS. Easy has three waves and Medium/Hard have five. As of 3.6.0 the mayday threat gate was removed, so which difficulty you meet is no longer tied to your own combat strength — Easy, Medium, and Hard can all appear from the start, and even a lightly armed player can be pulled into a Hard five-wave fight. The station itself is a space random encounter, so it appears only while you travel through open space. Full details are on **[Station Maydays](Station-Maydays)**. Other mayday-style events include [Stranded Golden Knight Wing](Stranded-Golden-Knight-Wing) rescues.

Attack waves arrive after the scene is established rather than all at once. A wave clears only when the station stops detecting its survivors, including anything its ships launched or called in. Do not assume a quiet first contact means the event is complete.

## Boss events

Boss encounters are major, announced threats selected through space encounter conditions rather than ordinary civilian traffic. Their definitions contain nearby-threat minimums, but the associated MES threat checks are disabled. VOID's Leviathan and GIRR's MRC07 top the firepower scale; Kraken-class events are boss-level fights too, despite their A-tier measured DPS. Poseidon's Wrath's Trident, Void Walkers' Kraken/Leviathan/ThunderKraken, and GIRR's MRC07 share one encounter-spacing rule, so only one of that group spawns within a given area. The Golden Knights' Sword of Justice uses a separate spacing rule: another Sword cannot spawn nearby, but it can coexist with a hostile boss. Bosses may bring escorts, drones, or reinforcements. Bosses can explode when destroyed, so move clear rather than parking against the hull for the final shots.

## Reinforcement and specialty encounters

Many encounters do not stay as they first appear. Timed and staged scenarios have a dedicated index at [Special Encounters](Special-Encounters); ship-native and general reinforcement mechanics remain on [Reinforcements & Specialty Encounters](Reinforcements-and-Specialty-Encounters). Destroying one wave does not guarantee that every scheduled response has arrived.
