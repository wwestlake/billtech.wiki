> **Status: Legacy / Superseded**

# Redstone Pipe Spec (v1)

This page defines the implementation spec for Tier 3 redstone logistics in Bill Tech.

Goal: add a clear, physical, stripe-aware redstone signal transport domain that matches existing Bill Tech pipe architecture.

---

## Design Goals

- Move redstone signal through pipe networks as a first-class transport domain.
- Reuse familiar Bill Tech rules: physical routing, visible connections, stripe/channel segmentation.
- Keep v1 deterministic and readable (no hidden wireless behavior).
- Support automation scale-up without replacing all vanilla redstone.

---

## v1 Scope

Implement the following in v1:

1. `redstone_pipe` block + block entity + connection rendering.
2. `signal_adapter` endpoint block:
   - Reads vanilla redstone into pipe network.
   - Emits network signal level to vanilla redstone.
3. `signal_meter` endpoint block for diagnostics (shows network level/channel).
4. Stripe-aware redstone network propagation (channel isolation like item/fluid/energy domains).

Out of scope for v1:

- Wireless signal transport
- Cross-dimension links
- Advanced logic blocks (`AND/OR/XOR` devices)
- Signal attenuation over distance (optional later)
- Complex UI-heavy programming

---

## Blocks

## `redstone_pipe`

Role:
- Carries a signal level (`0..15`) through connected redstone pipe segments.

Connection behavior:
- Connects to other redstone pipes if stripe/channel matches.
- Connects to redstone-domain endpoints as `endpoint`.
- No connection to fluid/item/gas/energy pipes.

Rendering:
- Same arm/end model language as other pipes.
- Optional stripe overlay support (if not inherited automatically from shared systems).

## `signal_adapter`

Role:
- Bridge between vanilla redstone and redstone pipe network.

Modes (minimum):
- `INPUT`: reads vanilla redstone level from configured side, injects to pipe network.
- `OUTPUT`: emits network level to configured side as vanilla redstone signal.
- `BIDIRECTIONAL` is optional for v1; if skipped, keep separate adapter blocks or side mode lock.

I/O config:
- Uses existing side configuration panel.
- Redstone domain uses same color semantics as other IO panels.

## `signal_meter`

Role:
- Read-only diagnostic endpoint.

Shows:
- Current network level (`0..15`)
- Stripe/channel identity (if available)
- Optional local source count (later)

Interface:
- Right-click status window in existing machine-style panel.

---

## Network Rules (v1)

Signal representation:
- Integer level `0..15`.

Network value rule:
- Effective channel value = `max(level)` from all active sources on that channel in that connected network.

Propagation:
- Recompute on topology/source change.
- v1 target: stable update behavior with low jitter.
- Delay model:
  - Preferred: immediate recompute with one scheduled tick debounce.
  - Acceptable: fixed 1-tick update cadence per network scan.

Stripe/channel isolation:
- Pipes with non-matching stripe signatures do not connect.
- Endpoints must obey the same channel constraints.

Conflict policy:
- Multiple sources are allowed.
- No source “ownership”; max-wins merge.

---

## Endpoint Semantics

Vanilla -> Pipe (`INPUT` adapter):
- Read vanilla redstone power from configured side.
- Inject that level as source contribution into redstone pipe network.

Pipe -> Vanilla (`OUTPUT` adapter):
- Drive vanilla redstone output equal to effective network level.
- Notify neighbors on value change.

Safety:
- Prevent feedback loops by tracking directionality or update origin where needed.
- Priority is predictable behavior over instant bidirectional mirror logic.

---

## Recipes and Gating

Tier target:
- Tier 3 signal infrastructure branch.

Suggested unlock dependency:
- After Tier 2+ automation (`item_controller`, `recipe_encoder`, `auto_crafter`) and core pipe striping familiarity.

Material direction:
- `redstone_pipe`: steel/plastic + redstone + cable-tier component.
- `signal_adapter`: redstone comparator/repeater + redstone pipe components + steel.
- `signal_meter`: redstone lamp/comparator + glass + redstone pipe components.

Balance intent:
- Cheaper than full machine automation, but not early-game free wiring.

---

## UX Expectations

- Visual pipe graph should match actual logical connectivity.
- Debugging should be straightforward:
  - Meter confirms level.
  - Stripe/channel explains segmentation.
  - Adapter mode visible in UI.

---

## Technical Fit

Implementation should follow existing patterns:

- `Block` + `BlockEntity` + `Menu` + `Screen` architecture.
- `ConnectionType` arm/endpoint state model.
- Shared side-config + `MachineMenuBase` behavior.
- Stripe matching via existing stripe utility.

Recommended code units (names tentative):

- `RedstonePipeBlock`, `RedstonePipeBlockEntity`, `RedstonePipeNetwork`
- `SignalAdapterBlock`, `SignalAdapterBlockEntity`
- `SignalMeterBlock`, `SignalMeterBlockEntity`
- `SignalAdapterMenu`, `SignalAdapterScreen`
- `SignalMeterMenu`, `SignalMeterScreen`

---

## Phase Plan

Phase 1:
- `redstone_pipe` transport + rendering + stripe-aware connectivity.

Phase 2:
- `signal_adapter` with `INPUT` and `OUTPUT` modes.

Phase 3:
- `signal_meter` diagnostics and polish.

Phase 4 (later):
- Advanced regulators/logic devices and optional attenuation rules.

---

## Acceptance Criteria (v1)

- Player can route a vanilla redstone signal through redstone pipe to a distant output.
- Stripe-separated redstone lines do not interfere.
- Graphical pipe connections accurately reflect logical connectivity.
- Signal adapter updates are stable and loop-safe in common builds.
- Signal meter reports expected values during live changes.
