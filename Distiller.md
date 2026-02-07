# Distiller

The **Distiller** refines crude oil into fuel fractions and sludge.

## Overview
- Powered Tier 1 machine.
- Splits crude oil into light fuel, heavy fuel, and sludge.

## Inputs and Outputs
- **Fluid input:** Crude Oil.
- **Fluid outputs:** Light Fuel, Heavy Fuel, Sludge.
- **Energy input:** power network.

## UI
- Standard machine UI (no click-to-insert).
- Input fluid slot is display-only.
- Output fluid slots are display-only.
- Side configuration is accessed via the config-mode toggle (see UI Side Configuration).

## Side Configuration
- Supports **fluids** and **power**.

## Process
```
1000 mB Crude Oil + Power -> 700 mB Light Fuel + 250 mB Heavy Fuel + 50 mB Sludge
```

## Recipe
Crafting recipe:

|   |   |   |
|---|---|---|
| Steel Ingot | Glass | Steel Ingot |
| Glass | Tank Block | Glass |
| Steel Ingot | Insulated Copper Cable | Steel Ingot |

## Notes
- Sludge is hazardous; see Sludge handling rules.
- See also: Coal Pyrolyzer, Oil Extractor.
