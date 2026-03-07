> **Status: Draft / In Development**

# Tier 3 Power Storage (Draft)

Tier 3 power needs storage that matches diesel and steam scale.

This page defines the first storage lane:

- Battery Bank family (long-duration storage)
- Capacitor Bank family (high-rate burst buffering)
- Shared S/M/L scaling

---

## Goals

- Buffer variable generation and demand spikes.
- Support both distributed bases and centralized plants.
- Provide clear tradeoffs between capacity and transfer rate.

---

## Storage Families

### Battery Banks (Energy Capacity Focus)

- High total capacity
- Moderate IO rates
- Best for day-to-day base reserve

Variants:

- Battery Bank S
- Battery Bank M
- Battery Bank L

### Capacitor Banks (Power Throughput Focus)

- Lower capacity than battery banks
- Much higher IO rates
- Best for machine startup spikes and burst loads

Variants:

- Capacitor Bank S
- Capacitor Bank M
- Capacitor Bank L

---

## Scaling Model

Use the same Tier 3 size language:

- S (Starter Industrial)
- M (Factory Standard)
- L (Heavy Industrial)

### Scaling Rules

- Capacity grows strongly with tier.
- Max insert/extract grows strongly with tier.
- Efficiency and idle loss tuning are separate levers.

Design target:

- Battery = reserve
- Capacitor = burst
- Combined systems should be the strongest design.

---

## Integration With Tier 3 Power

- Diesel generation pairs well with local capacitor buffers.
- Steam plants pair well with large battery banks plus line capacitors.
- Storage placement should shape factory layout decisions.

---

## IO and UX Requirements

- Side configuration for power input/output/both/none.
- Clear UI readouts:
  - Stored energy
  - Capacity
  - Current in/out rate
  - Max in/out limits
- Optional redstone control modes later:
  - Charge threshold
  - Discharge threshold

---

## Balance Guidelines

- Storage should not trivialize fuel logistics.
- Early tiers should still matter for small builds.
- Big storage should be expensive enough to feel like infrastructure.

---

## Open Decisions

- Do battery banks have idle leakage?
- Are capacitor banks physically unstable under extreme overload?
- Should parallel banks have diminishing returns?

---

## Status

- Tier: 3
- Branch: Practical Industry / Power
- Status: planning draft
