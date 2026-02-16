# Industrial Chemistry

This page defines the Tier 2 industrial chemistry path. The goal is to turn basic energy + pipes into crude oil extraction and refinery chains, then unlock higher tier fuels and chemical feedstocks without adding worldgen ores.

## Goals
- Provide a clear progression from Tier 1 fluids (coal oil, crude oil, methane) into Tier 2 fuels and chemical inputs.
- Avoid worldgen ores; derive all new materials from vanilla blocks or existing BillTech fluids.
- Keep the system modular: each machine has clear inputs/outputs and supports side configuration.

## Tier 2 Scope
- Oil well (energy-driven pump) that extracts crude oil from deep layers.
- Refinery chain to split crude oil into light/heavy fuels and byproducts.
- Chemical extraction steps for non-fuel materials (salts, acids, plastics precursors).
- Pressure gas handling for methane and other gases.

## Core Machines
- Oil Well: energy in, crude oil out. Requires pipe depth to deepslate or a valid deep-layer target.
- Refinery: crude oil in, light fuel + heavy fuel out, sludge byproduct.
- Distiller: splits crude or intermediate fluids into cleaner fractions.
- Cracker (future): converts heavy fuel into light fuel (energy intensive).
- Reactor: water + mineral powders + power -> industrial acids and bases.

## Tier 2 Refining Model (Three Stages)
This uses a simplified industrial flow: **Separation -> Transformation -> Synthesis**.

### Stage 1: Separation (Refinery)
Crude Oil -> Fractions (not final products)
- Light Fraction
- Medium Fraction
- Heavy Fraction
- Residue

### Stage 2: Transformation (Chemistry)
Fractions become capabilities, not products.

Light Fraction
- Light Fraction + Heat -> Fuel Gas
- Light Fraction + Acid -> Reactive Solvent

Medium Fraction
- Medium Fraction + Base -> Organic Solvent
- Medium Fraction + Heat -> Polymer Precursor

Heavy Fraction
- Heavy Fraction + Heat -> Lubricant Base
- Heavy Fraction + Acid -> Reactive Residue

Residue
- Residue + Acid -> Tar Slurry
- Residue + Heat -> Carbon Pitch (future use)

### Stage 3: Synthesis (Materials)
Now things become buildable.
- Organic Solvent + Polymer Precursor -> Plastic Resin
- Lubricant Base -> Machine Lubricant
- Polymer Precursor + Sulfur -> Rubber Compound
- Plastic Resin + Fiber -> Insulation / Casings

### Design Rules
- **Fractions are more important than products.**
- **Acids/bases control path, not quantity.**
- **Byproducts are unavoidable but reusable later.**
- **Names carry intent more than chemistry.**

## Primary Fluids
- Crude Oil: base feedstock for the refinery path.
- Light Fuel: Tier 2 generator fuel, later used for Tier 3 gasoline.
- Heavy Fuel: slower burn, used for heavy generators or cracking.
- Methane: gas fuel and chemical feedstock.
- Sludge: negative byproduct; must be handled or stored.

## Chemical Feedstocks (Planned)
- Plastic precursors from refined oil fractions.
- Salts/acids from refinery or distillation waste streams.
- Silicates and mineral traces from lava or deepslate processing.

## Inorganic Chemistry (Default List)
These come from a Grinder/Separator that processes vanilla stone and sediment blocks into mineral powders. The powders then feed acid/base production.

### Vanilla Sources
- Stone, Cobblestone, Andesite, Diorite, Granite
- Deepslate, Cobbled Deepslate, Tuff
- Basalt, Calcite
- Sand, Red Sand
- Clay, Mud (optional)

### Mineral Powders
- Silica Powder
- Lime Powder
- Alumina Powder
- Iron Oxide Powder
- Sodium Salt
- Soda Ash
- Sulfur Powder
- Phosphorus Powder

### Default Mapping (v1)
- Sand -> Silica Powder + Soda Ash.
- Red Sand, Sandstone -> Silica Powder + Sodium Salt.
- Calcite, Dripstone Block -> Lime Powder.
- Clay, Terracotta -> Alumina Powder.
- Stone, Deepslate, Tuff -> Iron Oxide Powder.
- Basalt, Blackstone, Netherrack -> Sulfur Powder.
- Glow Ink Sac -> Phosphorus Powder.
- Any run (low chance) -> Slag.

### Acids and Bases
- Sulfuric Acid (from sulfur + water + energy)
- Hydrochloric Acid (from sodium salt + water + energy)
- Phosphoric Acid (from phosphorus + water + energy)
- Sodium Hydroxide (from soda ash + water + energy)
- Quicklime (smelt lime powder)
- Limewater (from lime powder + water + energy)

### Nether-Derived (Fictional)
- Nether Brine (fluid): netherrack + water + energy; yields salts + trace powders.
- Obsidian Flux (fluid): basalt + lava + energy.
- Ember Resin (fluid): nether wart blocks + heat.
- Netherite Catalyst (powder): netherite scrap + sulfur powder (small yields).

### Byproducts
- Slag (powder): low-value mineral separation byproduct; can be reprocessed.
- Sludge (fluid): waste fluid that must be stored or handled.

## Organic Chemistry (Tier 2 Starter)
Crude oil is refined into fractions, then converted into plastics, rubber, and lubricants using heat and inorganic reagents.

### Primary Refinery Fractions
- Light Fuel (fluid): Tier 2 generator fuel.
- Heavy Fuel (fluid): heavy generator fuel or cracking feedstock.
- Naphtha (fluid): plastic precursor.
- Lubricant Base (fluid): raw lubricant feedstock.
- Bitumen (fluid): heavy residue for seals/asphalt.

### Secondary Processing
- Cracking: Heavy Fuel + energy -> Light Fuel + Naphtha.
- Polymerization: Naphtha + Catalyst -> Plastic Resin.
- Vulcanization: Plastic Resin + Sulfur -> Rubber.
- Refining: Lubricant Base + filtration -> Lubricant.

### Organic Materials
- Plastic Resin (item or fluid).
- Plastic Sheet (item).
- Rubber (item).
- Lubricant (fluid).
- Bitumen (fluid).

### Catalysts / Additives
- Sulfur (from inorganic chain).
- Acid wash (HCl or H2SO4) to boost yield or purity (optional).

## Rules and Constraints
- No new worldgen ores or blocks for this tier.
- Everything is craftable or machine-processed from vanilla sources.
- Machines use consistent side configuration for item/fluid/energy IO.

## Progression Summary
1) Tier 1: Coal Pyrolyzer or Deepslate -> Crude Oil.
2) Tier 2: Oil Well -> Crude Oil at scale.
3) Refinery + Distiller -> Light Fuel + Heavy Fuel + Sludge.
4) Fuel powers Tier 2 generators and unlocks deeper automation.

## Recipes (TBD)
- Oil Well
- Refinery
- Distiller upgrades
- Pressure Gas Pipe
- Pressure Vessel Tank

## Notes
- Balance values (rates, energy costs, yields) should be configurable.
- Sludge handling is required in the long run but should not be punishing in early Tier 2.

## Related Tier 3 Chemistry Notes
- [Tech Note: Synthetic Dyes and Colored Plastics](Tech-Note-Synthetic-Dyes-and-Colored-Plastics)
