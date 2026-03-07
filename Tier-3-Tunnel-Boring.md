> **Status: Draft / In Development**

# Tier 3 Tunnel Boring (Draft)

Tier 3 adds a mining automation branch centered on modular tunnel bores.

This path starts with a small scout bore and scales to industrial tunnel profiles.

---

## Bore Family

- **The Mite**: 1x1 tunnel bore
- **Tunnel Bore 2x2**
- **Tunnel Bore 3x3**
- **Tunnel Bore 4x4**
- **Tunnel Bore 5x5**

Progression is intended to be linear in size and complexity.

---

## The Mite (1x1 Entry Bore)

The Mite is a compact assembly intended for early Tier 3 exploration and utility boring.

### Primary Capabilities

- Cuts a 1x1 tunnel forward
- Reports ore encounters ahead and to side scan lanes
- Handles limited hazard mitigation (single-hole fill behavior)

### Suggested Assembly Layout

From front to back:

1. Bore head block
2. Storage block
3. Breaker/processing block
4. Power pack block

This should behave as one functional machine chain once assembled.

---

## Behavior Model

### Movement and Limits

- Bores forward one step at a time.
- Has a user-configurable travel limit.
- Also has an internal hard max range.
- Stops when either limit is reached.

### Hazard Handling

- Can carry a fill-block stack for emergency patching.
- Can fill one hole at a time to advance safely.
- Must stop/retreat if:
  - lava exposure exceeds patch capability
  - open space cannot be bridged by its fill rules

### Ore Reporting

- Scans forward and side lanes while moving.
- Emits ore reports to UI/log/device output.
- Reporting is informational first; auto-routing is optional future work.

---

## Scaling by Size

As bores get larger (2x2 through 5x5):

- Mining profile increases
- Power draw increases sharply
- Stabilization and hazard handling requirements increase
- Throughput and loot logistics requirements increase

Design intent:

- The Mite is a practical scout/utility machine.
- Larger bores are infrastructure projects.

---

## Integration Notes

- Strong synergy with Tier 3 practical modules (prospecting/mining).
- Strong dependency on Tier 3 power expansion and storage.
- Should integrate with item/fluid logistics for spoil handling and coolant/fill strategies.

---

## Open Decisions

- Retreat behavior on hazard failure: immediate reverse vs safe-stop mode.
- Ore report format: chat feed, block UI, controller bus, or all.
- Fill material policy: fixed block type vs whitelist.

---

## Status

- Tier: 3
- Branch: Tunnel Boring
- Status: planning draft
