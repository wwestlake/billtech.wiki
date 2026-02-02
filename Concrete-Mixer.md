# Concrete Mixer

The **Concrete Mixer** automates vanilla concrete production.

It exists for one reason:
> Making concrete by hand is tedious.

The Concrete Mixer follows the vanilla recipe exactly, while allowing water to be supplied as an optional upgrade to produce finished concrete blocks automatically.

---

## Overview

The Concrete Mixer combines sand, gravel, and optional dye into concrete materials at scale.

- Without water: produces **concrete powder**
- With water: produces **finished concrete**

The machine always produces a useful output and never wastes inputs.

---

## Inputs

### Required
- Sand
- Gravel

### Optional
- Dye  
- Water (fluid input)

---

## Output Rules

### With Water Supplied
- Output: **Concrete Blocks**
- Dye present -> colored concrete
- No dye -> white concrete

### Without Water Supplied
- Output: **Concrete Powder**
- Dye present -> colored concrete powder
- No dye -> white concrete powder

Water acts as an upgrade, not a requirement.

---

## Water Handling

- Accepts water from Bill Tech pipes or tanks
- Consumes water per batch when producing concrete blocks
- Does not require water to operate

This allows early-game use without fluid infrastructure and seamless upgrading later.

---

## Energy Use

The Concrete Mixer requires energy to operate.

- Energy consumption scales with throughput
- No energy -> no processing

---

## Design Philosophy

The Concrete Mixer respects vanilla mechanics while removing unnecessary manual steps.

> Mixing is automated.  
> Hydration is optional.  
> Progression is natural.

The machine saves time without reducing material cost.

---

## Progression Role

The Concrete Mixer is intended for:
- Bulk construction
- Infrastructure builds
- Factory-scale concrete production

It does not replace vanilla crafting early, but becomes indispensable as builds grow.

---

## See Also

- Industrial Tanks
- Fluid Pipes
- Chemical Mixers
- Material Processing
