> **Status: Legacy / Superseded**

# Redstone Pipe Network (Tier 3 Draft)

Tier 3 adds a dedicated redstone transport track that behaves like other BillTech pipe domains.

This page is a draft spec.

---

## Goals

- Move redstone through pipe infrastructure, not loose dust chains.
- Support color/domain isolation using stripe signatures.
- Convert between vanilla redstone and redstone-pipe form.
- Keep signal transport explicit and debuggable.

---

## Core Components

### Redstone Pipe

- New pipe type dedicated to redstone transport.
- Connects using standard connection logic and striping signatures.
- Supports covers, side config, and network segmentation patterns where applicable.

### Redstone Converter Devices

Two machine roles are required:

- **Dust to Pipe Converter**
  - Input: vanilla redstone item/signal source
  - Output: redstone carried in redstone-pipe domain

- **Pipe to Dust Converter**
  - Input: redstone from redstone-pipe domain
  - Output: vanilla redstone item/signal output

These may be one bidirectional block with mode switching or two dedicated blocks.

---

## Color and Domain Behavior

- Redstone pipes are stripe-capable like other pipes.
- Stripe signatures define compatible network segments.
- Different stripe signatures should not mix signal/material state.

Design target:

- Players can run parallel redstone channels in the same physical area without accidental cross-talk.

---

## Redstone Representation Model

Two valid design options:

### Option A: Materialized Redstone

- Redstone is treated as a transported resource unit.
- Pros: simple, consistent with other transport systems.
- Cons: less direct parity with vanilla signal mechanics.

### Option B: Signal Carrier

- Pipe carries signal level/state directly.
- Pros: closer to vanilla redstone behavior.
- Cons: more complex debugging and synchronization.

Initial recommendation: start with Option A, then layer signal-level features later.

---

## IO and UX Requirements

- Side configuration for input/output/both/none.
- Clear UI readout of:
  - Current mode (if bidirectional device)
  - Throughput
  - Buffer state
  - Active stripe/domain signature
- Visual state on blocks for troubleshooting.

---

## Balance Notes

- Should not make vanilla redstone obsolete at Tier 1/2.
- Tier 3 gating should require chemistry + automation milestones.
- Throughput and conversion rate should be configurable.

---

## Open Decisions

- Single converter with mode toggle vs two dedicated converter blocks.
- Whether signal-level logic ships in first release.
- How comparator behavior interacts with conversion outputs.

---

## Status

- Tier: 3
- Status: design draft
- Implementation: pending
