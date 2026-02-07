# Electric Furnace

The **Electric Furnace** is a Tier 1 powered smelter. It processes any vanilla smelting recipe using Bill Tech energy.

## Overview
- Powered replacement for the vanilla furnace.
- Uses Bill Tech energy instead of fuel.

## Inputs and Outputs
- **Item input:** smeltable items.
- **Item output:** smelted result.
- **Energy input:** power network.

## UI
- Standard machine UI (no click-to-insert).
- Place items via the input slot.
- Output is collected from the output slot.
- Side configuration is accessed via the config-mode toggle (see UI Side Configuration).

## Side Configuration
- Supports **items** and **power**.
- Configurable per side (see UI Side Configuration).

## Recipe
Crafting recipe:

|   |   |   |
|---|---|---|
| Steel Ingot | Steel Ingot | Steel Ingot |
| Steel Ingot | Furnace | Steel Ingot |
| Steel Ingot | Insulated Copper Cable | Steel Ingot |

## Process
```
Input Item + Power -> Smelted Item
```

## Notes
- Compatible with all vanilla smelting recipes.
- See also: Basic Combustion Generator.
