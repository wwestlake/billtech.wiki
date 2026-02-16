# Tier 3 Power Expansion (Draft)

Tier 3 begins with a missing lane in current progression: scalable power generation beyond Tier 1/Tier 1.5.

This page defines the initial Tier 3 power plan:

- Diesel generators (liquid-fuel combustion)
- Steam power (fuel-fired boiler + turbine path)
- HV power distribution (high-voltage cable lane)
- Scalable power storage (battery banks + capacitor banks)
- Scalable machine sizes

---

## Goals

- Fill the Tier 2/Tier 3 power gap.
- Convert Tier 2 refined fuels into practical large-scale power.
- Provide clear small/medium/large scaling choices.
- Keep machines "minecrafty" and modular.
- Provide robust storage for both reserve energy and burst demand.
- Prevent cable bottlenecks for Tier 3 machines.

---

## Fuel Basis

Primary fuels from current refining:

- Light Fuel
- Heavy Fuel
- Future diesel-grade blend (if separated later)

Support policy:

- Diesel family prefers refined liquid fuels.
- Steam family accepts broader burnable fuels (solid + liquid), with efficiency differences.

---

## Family A: Diesel Generators

Liquid-fuel electrical generation focused on compact footprint and high response.

### Variants

- **Diesel Generator S**
- **Diesel Generator M**
- **Diesel Generator L**

### Characteristics

- Fast ramp-up
- Good energy-per-block footprint
- Requires fluid handling and fuel logistics
- Heat/byproduct handling hook for future depth

---

## Power Distribution: HV Cable

Tier 3 generation requires a new cable tier to move power at industrial rates.

### Current Baseline (implemented)

- Cloth insulated cable: low transfer
- Insulated copper cable: medium transfer

### Tier 3 Addition (draft)

- **HV Cable** (new block)
- Intended for diesel/steam/storage trunk lines

### First-Pass Target Envelope

- Transfer rate: ~`1000` to `2000` per tick range (tunable)
- Distance budget: larger than current insulated cable tier
- Cost: materially significant (Tier 2 chemistry + Tier 3 components)

### Design Rules

- Mixed-tier cable networks should still clamp to weakest segment.
- HV is for trunking; smaller tiers remain useful for local machine branches.

---

## Family B: Steam Power

Fuel -> heat -> steam -> turbine path focused on throughput and industrial layouts.

### Core Blocks

- **Boiler** (produces steam)
- **Steam Turbine** (converts steam to energy)
- Optional later: **Condenser / Feedwater Loop**

### Variants

- Boiler S/M/L
- Turbine S/M/L

### Characteristics

- Larger footprint, better sustained scaling
- Multi-block-feel progression without mandatory huge structures at first
- Better fit for centralized base power

---

## Size Scaling Model

All Tier 3 power machines use shared scaling tiers:

- **S (Starter Industrial)**
- **M (Factory Standard)**
- **L (Heavy Industrial)**

### Scaling Rules

- Throughput increases by size tier.
- Efficiency improves slightly with tier (not purely linear).
- Upfront craft/material complexity increases per tier.
- IO requirements (fuel in, byproduct out, cooling) scale with size.

Design target:

- S for early entry.
- M for normal factory backbone.
- L for late-game centralized plants.

---

## Storage Track

See: [Tier 3 Power Storage (Draft)](Tier-3-Power-Storage)

Tier 3 power storage has two roles:

- **Battery Bank family (S/M/L):** high capacity reserve
- **Capacitor Bank family (S/M/L):** high-rate burst buffering

Generation without storage should work, but storage should unlock stable factory behavior.

---

## Progression Order (Recommended)

1. Diesel Generator S (first Tier 3 power unlock)
2. HV Cable
3. Battery Bank S + Capacitor Bank S
4. Boiler S + Turbine S
5. Diesel M, Steam M, and Storage M
6. Diesel L, Steam L, and Storage L

This creates a practical progression while preserving meaningful choices.

---

## Practical Integration

- Tie into existing fluid pipe/tank ecosystem.
- Encourage dedicated fuel bus design (striped lanes).
- Make power routing choices visible in base architecture.

---

## Balance Guidelines

- Tier 1/Tier 1.5 remains valid for early game and outposts.
- Tier 3 should feel stronger through system design, not only raw numbers.
- Fuel quality should matter.
- Bigger machines should reward planning, not just cost.

---

## Open Decisions

- Keep diesel as one fuel class or add explicit diesel blend fluid?
- Steam as simple single-block chain first, or immediate multiblock complexity?
- Byproducts in first release (exhaust/ash/heat) or phase 2?

---

## Status

- Tier: 3
- Branch: Practical Industry / Power
- Status: planning draft
