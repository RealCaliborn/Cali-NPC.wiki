[Home](Home) · [Special Encounters](Special-Encounters)

# GIRR Probe Traps

Class A and B probes can be bait. Their ambush profiles select a Modified Hauler, Transport, Miner, or Merchant group.

| Trap | Trigger and timing | Result |
|---|---|---|
| Class A rapid ambush | Player within 4.8 km; fires once | One converted support group |
| Class A delayed trap | Within 4.8 km or detection within 8 km; 90–150 seconds | One converted support group |
| Class B delayed trap | Within 4.8 km or detection within 8 km; 90–150 seconds | One converted support group |
| Self-destruct probe | Assigned probe behavior | Warning followed by detonation |

The support ship is randomly selected. Keep distance and expect a seemingly empty contact to become a wider fight.

The two Class-A rapid-proximity definitions explicitly carry both cooldown
endpoints. This avoids RivalAI normalizing a half-authored 6-second rearm range
to its 1 ms default maximum. Both triggers start ready and can fire only once, so
the correction does not delay the initial ambush, add another ambush, or increase
its ship cap.
