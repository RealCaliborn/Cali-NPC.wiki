# Faction Color Palettes

Every Cali-NPC faction has a signature paint scheme. The current prefab set also contains lighter/darker variants of those anchors, especially on the 3.8.0 hulls. The tables therefore list the dominant current values plus established darker variants rather than implying that every block uses one exact triplet.

**How to read the values**

- **`ColorMaskHSV`** is the authoritative value, shown to six decimals from the current prefabs. Use it when matching a faction paint; tiny last-digit differences in the XML are normal float serialization.
- **Hex** and **Picker HSV** are provided for visual reference only. They are computed from the
  mask via SE's standard offset conversion (see the note at the bottom) and are an sRGB
  approximation — close, but the mask triplet is what actually reproduces the color in-game.

---

## VOID — Void Walkers
*Charcoal warhulls with blood-red trim.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull | `0 / -0.8 / -0.3` | `#404040` | H0 S0 V25 |
| Red accent | `0 / 0 / 0.05` | `#991F1F` | H0 S80 V60 |
| White trim | `0 / -0.95 / 0.4` | `#F2F2F2` | H0 S0 V95 |

## PRTH — Poseidon's Wrath
*Deep royal blue with bronze and an olive accent.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull (dominant) | `0.652778 / 0.2 / 0.15` | `#000FB3` | H235 S100 V70 |
| Hull (dark variant) | `0.652778 / 0.2 / 0.05` | `#000D99` | H235 S100 V60 |
| Bronze (dominant) | `0.108333 / 0.2 / 0.13` | `#AD7100` | H39 S100 V68 |
| Bronze (dark variant) | `0.108333 / 0.2 / 0.03` | `#946000` | H39 S100 V58 |
| Olive accent | `0.145833 / 0.694118 / -0.333333` | `#373000` | H52 S100 V22 |
| White trim | `0 / -0.8 / 0.55` | `#FFFFFF` | H0 S0 V100 |

## GIRR — Gerry's Regiment
*Scavenger charcoal with hazard amber.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull | `0 / -0.8 / -0.3` | `#404040` | H0 S0 V25 |
| Hazard amber | `0.122222 / 0.05 / 0.46` | `#FFC526` | H44 S85 V100 |
| White trim | `0 / -0.8 / 0.4` | `#F2F2F2` | H0 S0 V95 |

## GKNT — Golden Knights
*Dark military olive with grey.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull | `0.145833 / 0.694118 / -0.333333` | `#373000` | H52 S100 V22 |
| Grey | `0.277778 / -0.955882 / 0.066667` | `#9D9D9D` | H100 S0 V62 |
| Light neutral | `0 / -0.8 / 0.17` | `#B8B8B8` | H0 S0 V72 |

## ECHO — The Enclave
*Near-black hulls with electric-blue running lights.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull | `0 / -0.8 / -0.45` | `#1A1A1A` | H0 S0 V10 |
| Electric blue | `0.622222 / -0.04 / 0.49` | `#3D71FF` | H224 S76 V100 |
| Grey | `0 / -0.8 / 0` | `#8C8C8C` | H0 S0 V55 |
| Light grey variant | `0 / -0.8 / 0.1` | `#A6A6A6` | H0 S0 V65 |

## BASS — Blackmoon Allied Security Services
*Rust brown with hazard orange.*

| Role | ColorMaskHSV | Hex | Picker H/S/V |
|---|---|---|---|
| Hull (dominant) | `0.080556 / -0.45 / -0.17` | `#614F3F` | H29 S35 V38 |
| Hull (dark variant) | `0.077778 / -0.45 / -0.27` | `#473A2E` | H28 S35 V28 |
| Hazard orange (dominant) | `0.083333 / 0.2 / 0.48` | `#FF8000` | H30 S100 V100 |
| Hazard orange (dark variant) | `0.083333 / 0.2 / 0.38` | `#ED7700` | H30 S100 V93 |

---

**About the conversion.** Space Engineers stores paint as an HSV *offset* mask, not a direct color.
To get the displayed color: hue is used directly (`H = mask.X × 360`), while saturation and value
are offsets — `S = clamp(mask.Y + 0.8, 0, 1)` and `V = clamp(mask.Z + 0.55, 0, 1)` — then converted
HSV→RGB for the hex. The hex/picker columns above are that approximation; the `ColorMaskHSV` triplet
is the exact stored value and the one to paint with.
