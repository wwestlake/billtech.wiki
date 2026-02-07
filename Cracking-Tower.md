# Cracking Tower

The Cracking Tower refines crude oil into four fractions used by Tier 2+ chemistry.

## Structure

- **4x Cracking Tower blocks** stacked vertically.
- **Cracking Tower Controller** placed in front of the bottom segment.
- When assembled, the tower changes to a single tall structure with output markers on each segment.

## Inputs

- **Crude Oil** (fluid) via pipe.
- **Energy** via cable.

## Outputs

All outputs are fluids:

- **Light Fraction** (top segment)
- **Medium Fraction** (upper‑middle segment)
- **Heavy Fraction** (lower‑middle segment)
- **Residue** (bottom segment)

Outputs are pushed to the configured fluid output side.

## Default IO

- **Fluid input**: left of the controller face.
- **Fluid output**: right of the controller face.
- **Energy input**: bottom.

Use the IO configuration screen to change sides.

## Recipe

- `SSS / SGS / SSS`
  - `S` = Steel Ingot
  - `G` = Glass

Controller:

- `SGS / STS / SWS`
  - `S` = Steel Ingot
  - `G` = Glass
  - `T` = Distiller
  - `W` = Insulated Copper Cable
