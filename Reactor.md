# Reactor

The **Reactor** converts water + mineral powders into acids and bases using power.

## Overview
- Tier 2 chemistry machine.
- Consumes **water** and **power**.
- Produces one of the base acids or bases.

## Inputs and Outputs
- **Item input:** Sulfur Powder, Sodium Salt, Phosphorus Powder, Soda Ash, or Lime Powder.
- **Fluid input:** Water.
- **Fluid output:** Sulfuric Acid, Hydrochloric Acid, Phosphoric Acid, Sodium Hydroxide, or Limewater.
- **Energy input:** power network.

## UI
- Standard machine UI (no click-to-insert).
- Input is placed via the item input slot.
- Water and output are fluid slots (display-only).
- Side configuration via the config-mode toggle (see UI Side Configuration).

## Side Configuration
Supports **items**, **fluids**, and **power**.

## Process
```
Sulfur Powder + Water + Power -> Sulfuric Acid (1000 mB)
Sodium Salt + Water + Power -> Hydrochloric Acid (1000 mB)
Phosphorus Powder + Water + Power -> Phosphoric Acid (1000 mB)
Soda Ash + Water + Power -> Sodium Hydroxide (1000 mB)
Lime Powder + Water + Power -> Limewater (1000 mB)
```

## Recipe
```
S S S
S F S
S P S
```
- **S** = Steel Ingot  
- **F** = Electric Furnace  
- **P** = Fluid Pipe

## Notes
- Water is required for every batch.
- Output is fluid only (pipe/tank it out).
