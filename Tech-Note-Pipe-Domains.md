# Tech Note: Pipe Domains & Cross-Domain Machines

## Summary
We are introducing **pipe domains** to prevent direct mixing of incompatible fluids and to enable clean, modular systems (water, lava, steam, etc.). Pipes only connect within the same domain. Machines are the only place where cross-domain conversion happens.

---

## Core Concepts

### 1) Pipe Domains
Each pipe belongs to a **domain**:
- `WATER`
- `LAVA`
- `STEAM`
- (future: `OIL`, `ACID`, `CHEM`, etc.)

**Rule:** Pipe ↔ pipe connections only if they share the same domain.

### 2) Machine Ports
Machines expose **ports** for specific domains:
- Inputs: one or more domains (e.g., WATER + LAVA)
- Outputs: one domain (e.g., STEAM)

**Rule:** Pipe ↔ machine connection allowed only if the machine port supports that domain.

### 3) Cross-Domain Conversion
Only machines can transform fluids between domains.

Example:
- **Steam Generator**
  - Inputs: `WATER` + `LAVA`
  - Output: `STEAM`
  - Result: Water/Lava pipes feed in, Steam pipe outputs.

---

## Example: Steam Generator

**Inputs**
- Water Pipe (domain: WATER)
- Lava Pipe (domain: LAVA)

**Output**
- Steam Pipe (domain: STEAM)

**Behavior**
- Consumes water + lava
- Produces steam in its output storage
- Steam flows through steam pipes only

---

## Tiers / Pressure (Optional)
We can model pressure as **tiered limits** rather than simulation:
- **Tier 1**: low rate / short range
- **Tier 2**: higher rate / longer range

Each domain can have its own rate & distance limits.

---

## Why This Architecture
- Prevents accidental fluid mixing
- Enables clean cross-domain gameplay (steam, acid, etc.)
- Keeps pipe logic simple and scalable
- Machines become the “logical boundary” for conversions

---

## Implementation Sketch
- `PipeDomain` enum: WATER, LAVA, STEAM, ...
- `PipeTier` data: maxRate, maxDistance, allowed domains
- `PipeBlock` has domain + tier
- Network scan only follows same-domain pipes
- Machines expose domain-specific storages

---

## Future Extensions
- Pressure tiers for STEAM
- Domain-specific visuals (steam pipes glow/condense)
- Safety constraints (e.g., lava pipes require steel + blackstone)
