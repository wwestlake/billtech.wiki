# Tech Note: Synthetic Dyes and Colored Plastics

## Summary

This note defines a chemistry-based color pipeline so BillTech progression is not gated by flower farming.

Goals:

- Produce vanilla-equivalent dyes through machines.
- Produce durable colored plastics for Tier 3 practical manufacturing.
- Keep color production integrated with existing Tier 2 chemistry.

---

## Design Intent

- Dyes become a chemistry product, not only a farming product.
- Vanilla flowers remain valid early-game, but chemistry becomes the scalable route.
- Colored plastics become the preferred Tier 3 visual/industrial material layer.

---

## Core Outputs

### 1) Synthetic Dye Pigments

- `synthetic_red_dye`
- `synthetic_yellow_dye`
- `synthetic_blue_dye`
- plus full 16-color set via blending chain

### 2) Vanilla Dye Equivalents

Each synthetic dye should be convertible into its vanilla counterpart:

- `synthetic_red_dye` -> `minecraft:red_dye`
- etc.

This preserves compatibility with vanilla recipes and other mods.

### 3) Colored Plastics

- `plastic_sheet_<color>` (16 variants)
- Optionally later:
  - colored plastic casings
  - colored conduit covers
  - visual coding parts for machines

---

## Pipeline Overview

## Stage 1: Feedstocks

From existing chemistry/material flow:

- Aromatic or hydrocarbon feedstock from distillation/cracking
- Inorganic powders (e.g., sulfur, iron oxide, etc.) where needed
- Acids/bases for reaction control

---

## Stage 2: Pigment Intermediates

Produce pigment bases using reactor-style chemistry:

- `pigment_base_red`
- `pigment_base_yellow`
- `pigment_base_blue`

Then stabilize into synthetic dyes.

---

## Stage 3: Synthetic Primary Dyes

Primary machine outputs:

- `synthetic_red_dye`
- `synthetic_yellow_dye`
- `synthetic_blue_dye`

These act as chemistry-native color primitives.

---

## Stage 4: Full Color Expansion

Blend primaries into 16-color set using mixer/recipe layer.

Examples:

- red + yellow -> orange
- red + blue -> purple
- blue + green analog path for cyan/light variants
- white/black modulation path for light/dark variants

---

## Stage 5: Vanilla Dye Conversion

Add simple conversion recipes:

- synthetic dye -> vanilla dye (1:1 or tuned ratio)

This ensures:

- existing dye-accepting systems continue working
- no special-case handling needed for most crafting

---

## Stage 6: Colored Plastic Production

Use synthetic dyes with plastic chemistry outputs:

- `plastic_sheet` + synthetic dye -> `plastic_sheet_<color>`

Preferred machine path:

- dedicated coloring/mixing process (scalable, automatable)

Fallback path:

- shaped/shapeless recipes for first implementation pass

---

## Machine Candidates

- Reactor (chemical pigment synthesis)
- Distiller/Cracking outputs for organic precursors
- Future `Color Mixer` or `Polymer Colorizer` machine for high-volume production

---

## Balance Guidelines

- Flower dyes remain valid for early game and low volume.
- Chemistry dyes should become more efficient at scale.
- Colored plastics should be materially useful, not cosmetic-only.
- Avoid forcing all players into full chemistry just to color one block.

---

## Integration Targets

- Pipe striping and network labeling
- Redstone pipe color-domain workflows
- Modular armor visual coding / module coding
- Machine casing and factory zoning visuals

---

## Open Decisions

- Whether synthetic dyes are direct vanilla-tagged dyes or separate items with conversion.
- Exact machine for color blending in first pass.
- Whether colored plastics alter mechanical properties or remain cosmetic+crafting utility.

---

## Status

- Tier: 3 support lane (uses Tier 2 chemistry)
- Status: technical draft
