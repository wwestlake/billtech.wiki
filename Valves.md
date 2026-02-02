# Valves

**Valves** control fluid flow in Bill Tech pipe networks.

Pipes move fluids.  
Valves decide *when* and *where* they move.

Valves are placed inline on pipes and act as explicit control points for industrial and chemical processes.

---

## Overview

Valves allow players to start, stop, and route fluid flow without breaking pipes.

They are essential for:
- chemical processing
- multi-tank systems
- byproduct handling
- safe operation of volatile fluids

Bill Tech valves are simple, visible, and predictable.

---

## Valve Tiers

Bill Tech provides three valve tiers, each adding more control without replacing the previous ones.

---

## Manual Valve

The **Manual Valve** is the most basic form of flow control.

### Behavior
- On / Off only
- Toggled by player interaction
- Does not require energy

### Use Cases
- Isolating parts of a pipe network
- Temporary shutdowns
- Simple routing

Manual valves introduce flow control without automation.

---

## Remote Valve

The **Remote Valve** allows flow to be controlled without direct interaction.

### Behavior
- Open or Closed state
- Requires energy to operate
- Can be toggled remotely

### Use Cases
- Centralized control panels
- Hard-to-reach pipe sections
- Controlled startup and shutdown sequences

If power is lost, the valve returns to its default state.

---

## Automatic Valve

The **Automatic Valve** responds to signals and system state.

### Behavior
- Controlled by signals or redstone
- Can open or close based on external conditions
- Requires energy

### Typical Control Sources
- Tank Controller fill level
- Machine state
- Redstone signals

### Use Cases
- Overflow protection
- Automatic diversion
- Process sequencing
- Safety cutoffs

Automatic valves allow factories to regulate themselves.

---

## Placement Rules

- Valves are placed inline on pipes
- One valve occupies one block
- Valve state is visually indicated

Valves do not store fluids and do not modify fluid properties.

---

## Failure Behavior

Valves fail predictably:

- No power -> default state
- Broken valve -> no flow
- Invalid signal -> no change

Valves never destroy fluids unless explicitly configured to do so.

---

## Design Philosophy

Valves exist to introduce **intent** into fluid systems.

> Pipes move matter.  
> Valves control decisions.

Complexity belongs in control points, not everywhere.

---

## See Also

- Fluid Pipes
- Industrial Tanks
- Tank Controller
- Chemical Processing
