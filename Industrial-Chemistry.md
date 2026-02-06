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
- Sulfur Powder

### Acids and Bases
- Sulfuric Acid (from sulfur + water + energy)
- Hydrochloric Acid (from sodium salt + water + energy)
- Sodium Hydroxide (from sodium salt + water + energy)
- Quicklime / Limewater (from lime powder + water + energy)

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
