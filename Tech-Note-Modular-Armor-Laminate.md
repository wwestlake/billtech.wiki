# Tech Note: Modular Armor Laminate Process

## Summary

This note defines the **base armor material pipeline** for Tier 3 modular armor.

Goal:

- Produce a high-tech laminate that is **midgame-significant**.
- Make base armor quality around **diamond to slightly above**.
- Reserve major power spikes for addons/modules.

---

## Product Definitions

### Final Base Material

- `industrial_laminate_plate`
- Used to craft base modular armor pieces (helmet/chest/legs/boots)

### Material Identity

The laminate is a layered composite:

- Carbon structural layer (strength/weight)
- Ceramic barrier layer (heat/chemical resistance)
- Hardened steel mesh layer (impact/load)
- Polymer seal layer (flexibility/containment)

---

## Design Constraints

- No worldgen dependency: all ingredients derive from vanilla + existing BillTech processes.
- Must use established Tier 2 machine chain.
- Must be scalable and automatable.
- Must not invalidate addon progression.

---

## Required Intermediates (Draft)

- `carbon_weave`
- `ceramic_matrix`
- `hardened_steel_mesh`
- `seal_polymer`
- `industrial_laminate_plate` (final)

---

## Machine Path (Tier 2-Compatible)

## Stage 0: Foundation Inputs

From current progression:

- `steel_ingot`
- Tier 2 powders (`silica`, `alumina`, `lime`, etc.)
- Tier 2 fluids (`light_fuel`, `heavy_fuel`, acids/bases)
- vanilla support materials (paper/leather/honeycomb/etc. as needed)

---

## Stage 1: Carbon Feedstock to Carbon Weave

### Source

- Distillation/cracking branch provides hydrocarbon fractions.

### Machines

- `distiller`
- `cracking_tower_controller`
- `paper_press` or future dedicated weave machine

### Draft Flow

1. Convert hydrocarbon feedstock into `polymer_precursor` (item/fluid implementation choice).
2. Press precursor into `carbon_weave`.

### Output

- `carbon_weave`

---

## Stage 2: Ceramic Layer

### Source

- Inorganic chemistry chain.

### Machines

- `grinder` + `separator`
- `reactor`
- `electric_furnace` (for sintering/calcining if needed)

### Draft Flow

1. Use `silica_powder` + `alumina_powder` (+ optional binder chemistry).
2. Process/sinter into `ceramic_matrix`.

### Output

- `ceramic_matrix`

---

## Stage 3: Reinforcement Mesh

### Source

- Steel branch + chemical treatment.

### Machines

- `electric_furnace`
- `reactor` (optional treatment chemistry)
- `paper_press` or future rolling machine

### Draft Flow

1. Steel is treated/tempered.
2. Flattened/rolled into `hardened_steel_mesh`.

### Output

- `hardened_steel_mesh`

---

## Stage 4: Seal Polymer

### Source

- Organic chemistry outputs + acid/base route.

### Machines

- `reactor`
- `distiller`/`cracking_tower_controller` (feedstock prep)

### Draft Flow

1. Create stabilized polymer blend.
2. Cure into `seal_polymer`.

### Output

- `seal_polymer`

---

## Stage 5: Lamination

### Machine

- `Laminate Press` (new Tier 3 machine)  
  or temporary reuse of `paper_press` for first implementation pass.

### Inputs

- `carbon_weave`
- `ceramic_matrix`
- `hardened_steel_mesh`
- `seal_polymer`
- energy

### Output

- `industrial_laminate_plate`

---

## Stage 6: Base Armor Crafting

Craft base modular armor parts from:

- `industrial_laminate_plate`
- standard structural components (buckles, fasteners, control sockets)

Resulting base armor stats target:

- Protection: diamond to slight plus
- Durability: slightly above diamond
- Utility: intentionally limited without addons

---

## Performance and Balance Targets

- Base armor is strong but not all-purpose.
- Addons deliver specialization (flight, scanning, mining, farming, etc.).
- Laminate cost is meaningful but not late-endgame extreme.
- Full automation should be feasible after Tier 2 infrastructure maturity.

---

## First Implementation Scope (Recommended)

Minimal viable laminate path:

1. Add three intermediate items:
   - `carbon_weave`
   - `ceramic_matrix`
   - `hardened_steel_mesh`
2. Use existing machines to produce each.
3. Add one lamination recipe/machine output:
   - `industrial_laminate_plate`
4. Craft base modular armor from laminate + steel.

Defer:

- advanced byproducts
- thermal/pressure edge mechanics
- multi-step curing variants

---

## Config Surface (Suggested)

Expose in config:

- item outputs per batch
- energy per process
- process time
- optional catalyst multipliers
- lamination yield and cost scalar

---

## Open Decisions

- Dedicated `Laminate Press` now vs reusing `Paper Press` temporarily.
- Polymer implementation as item vs fluid.
- Final naming:
  - `industrial_laminate_plate`
  - alt: `carbonfire_laminate_plate` (if lore naming chosen)

---

## Status

- Tier: 3
- Branch: Practical Gear
- Status: technical draft
