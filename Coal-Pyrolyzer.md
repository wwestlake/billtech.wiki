# Coal Pyrolyzer

The **Coal Pyrolyzer** converts coal into crude oil using power.

## Overview
- Powered Tier 1 machine.
- Produces crude oil for the refinery chain.

## Inputs and Outputs
- **Item input:** Coal or Charcoal.
- **Fluid output:** Crude Oil (1000 mB per item).
- **Energy input:** power network.

## UI
- Standard machine UI (no click-to-insert).
- Input is placed via the input slot.
- Output is fluid; the fluid slot is display-only.
- Side configuration is accessed via the config-mode toggle (see UI Side Configuration).

## Side Configuration
- Supports **items**, **fluids**, and **power**.

## Process
```
Coal/Charcoal + Power -> 1000 mB Crude Oil
```

## Recipe
Crafting recipe:

|   |   |   |
|---|---|---|
| Steel Ingot | Steel Ingot | Steel Ingot |
| Steel Ingot | Grindstone | Steel Ingot |
| Steel Ingot | Electric Furnace | Steel Ingot |

## Notes
- The output is crude oil (direct), not coal oil.
- See also: Oil Extractor, Distiller.
