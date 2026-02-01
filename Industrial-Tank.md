# Industrial Tanks

**Industrial Tanks** are the primary fluid storage system in Bill Tech.

They are modular, structural, and physically scale with the factory that uses them.  
Tank capacity is determined by construction, not by arbitrary tiers.

If you need more storage, you build more tank.

---

## Overview

Bill Tech tanks are built from individual **Tank Blocks** that connect together to form a single fluid volume.

- Tanks are structures, not items
- Capacity scales with size
- Fluid state is visible and physical
- One tank stores one fluid type

Tanks are designed for industrial chemistry, not convenience shortcuts.

---

## Tank Blocks

The **Tank Block** is the basic containment unit.

- Each block contributes a fixed amount of capacity
- Tank blocks connect when placed face-to-face
- Connected blocks merge into a single tank volume

A single block functions as a very small tank.  
Larger tanks are built by adding more blocks.

Tank blocks have no UI and no logic.

---

## Connected Tank Behavior

When tank blocks touch:
- They form one combined tank
- Fluid levels equalize automatically
- Total capacity is the sum of all blocks

Breaking a tank block:
- Reduces total capacity
- May force excess fluid out of the system
- Can interrupt connected processes

Tank layout matters.

---

## Fluid Rules

- A tank structure can contain **only one fluid type**
- Attempting to insert a different fluid will fail
- Fluids do not mix

If multiple fluids are required, separate tanks must be built.

---

## Tank Controller

The **Tank Controller** is the control and monitoring block for tanks.

It can be attached to any face of a tank structure.

The controller provides:
- Fluid type display
- Current volume
- Total capacity
- Visual fill level

Without a controller, tanks still function but cannot be monitored or controlled.

---

## Control and Automation

Tank Controllers may provide:
- Redstone or signal output based on fill level
- Control points for valves
- Integration with chemical processes

The tank itself remains passive.  
All intelligence is centralized in the controller.

---

## Interaction with Pipes

- Pipes can connect directly to tank blocks
- Alternatively, pipes may be restricted to connect only to controllers (configuration dependent)

Fluid movement is handled by the pipe network.  
Tanks only store and release fluid.

---

## Material Progression

Different tank materials may exist with different properties:

- Basic tanks for water and non-reactive fluids
- Reinforced tanks for oils and fuels
- Specialized tanks for corrosive or volatile chemicals

All tanks follow the same structural rules.

---

## Design Philosophy

Industrial Tanks follow one rule:

> Storage should be visible, physical, and proportional.

There are no invisible upgrades.  
There are no tier numbers.

Capacity is built, not unlocked.

---

## See Also

- Fluid Pipes
- Tank Controller
- Valves
- Chemical Processing