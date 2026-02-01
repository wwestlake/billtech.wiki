# Basic Combustion Generator

The **Basic Combustion Generator** is the first power-producing machine in Bill Tech.

It converts common combustible items into low-tier energy and is designed to be simple, forgiving, and automation-friendly.

This generator introduces power infrastructure without automation logic or control systems.

---

## Overview

The Basic Combustion Generator burns solid fuel items to produce energy for Tier 1 machines.

It is intended to support early industrial setups such as:
- pumps
- concrete mixers
- basic processing machines

The generator prioritizes reliability and ease of use over efficiency or intelligence.

---

## Fuel Input

### Accepted Fuels
- Coal
- Charcoal
- Wood logs
- Wooden planks
- Wooden tools

Additional fuels may be supported by default Minecraft fuel rules.

### Insertion Rules
- Accepts fuel via **hoppers**
- Fuel may be inserted from **any side**, including the top
- Internal fuel buffer holds up to **one full stack**
- Burns fuel **one item at a time**

If fuel is present, the generator runs automatically.

---

## Power Output

- Produces **low-tier energy**
- Designed to run approximately **three Tier 1 machines**
- Outputs power from **any side**
- Each side can be individually configured as:
  - enabled output
  - disabled output

There is no output priority or routing logic.

---

## Internal Buffer

- Contains a small internal energy buffer
- Prevents power stuttering during short load changes
- Does not store large amounts of energy

This generator is meant to be used continuously, not as a battery.

---

## User Interface

The generator interface provides:
- Fuel slot
- Burn progress indicator
- Internal energy level display
- Per-face power output configuration

No additional controls or logic are present.

---

## Behavior Rules

- Runs automatically when fuel is available
- Stops when fuel is depleted
- Requires no redstone input
- Cannot be upgraded
- Does not explode or fail catastrophically

The generator always behaves predictably.

---

## Recipe

The Basic Combustion Generator is crafted using:

- Basic Machine Casing
- Furnaces
- Pistons
- Copper Ingots
- Redstone components

The recipe is intended to be affordable but not trivial.

---

## Design Philosophy

The Basic Combustion Generator follows one rule:

> Tier 1 power should work, not think.

Fuel goes in from anywhere.  
Power comes out from anywhere.  
Automation and control come later.

---

## See Also

- Pumps
- Fluid Pipes
- Industrial Tanks
- Valves