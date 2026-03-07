> **Status: Legacy / Superseded**

# Plant Control Spec (v1)

This page defines a central monitoring/control concept for Bill Tech chemical plants.

Goal: allow operators to monitor and control machine operation from a central location without adding unnecessary cable clutter.

---

## Core Concept

Use one physical cable network with two logical layers:

- **Power Layer:** existing energy transfer.
- **Control Layer:** low-bandwidth machine telemetry and commands.

Control signals ride on power lines, so plants can use one cable trunk for both power and automation control.

Cable progression target for Tier 3:

- `hv_shielded_cable`: yellow HV power trunk (energy only)
- `hv_shielded_power_comm_cable`: yellow HV power + control-capable trunk

---

## Why This Fits Bill Tech

- Chemical plants need centralized operation and safety interlocks.
- Shared cable infrastructure reduces block spam and keeps layouts readable.
- Matches industrial feel: one conduit/tray carrying power + control.
- Keeps room for later expansion into advanced plant automation.

---

## v1 Scope

1. Add control-channel support to Tier 3 HV power+comm cable lane.
2. Add a **Plant Control Console** block with a central UI.
3. Add machine-side control interface for selected machines.
4. Support basic telemetry + command writing from console.
5. Define safe fallback behavior when control network is unavailable.

Out of scope for v1:

- Scriptable logic language
- Wireless/global control
- Historical trend storage
- Full PID/advanced loop control

---

## Network Model (v1)

## Device Identity

Each control-capable machine has:

- `device_id` (stable internal id)
- optional display name
- machine type

## Transport

- Shared with cable network tick/update flow.
- Target update cadence: every `10` ticks.
- Payload types: `bool`, `int`, `enum`, `string (short label only)`.

## Priority Rules

1. Local hard stop / safety trip
2. Remote command from console
3. Local default machine behavior

On control-loss:

- machine enters defined safe mode (`hold`, `stop`, or `local-only` depending on machine type).

---

## Plant Control Console

Role:

- single operator station for network visibility and command.

UI capabilities:

- list discovered devices
- show live status values
- write command values
- show alarm/fault flags

v1 controls per device (baseline):

- `enabled` (bool)
- `mode` (enum, machine-specific)
- `setpoint` (int, machine-specific)
- `alarm_enable` (bool)

v1 telemetry baseline:

- `online`
- `energy_stored` / `energy_capacity`
- `active`
- `fault_code` (0 = none)
- one machine-specific process value (e.g., progress, output buffer, pressure proxy)

---

## Machine Control Interface

Define a shared interface (concept):

- read telemetry map
- apply command map
- return validation/state errors

Suggested first-wave machines:

1. Distiller
2. Reactor
3. Cracking Tower Controller
4. Pump
5. Tank Controller

Later waves:

- Methane chain
- Steam chain
- Mad Scientist branch devices

---

## Alarms and Interlocks (v1)

Basic alarm classes:

- `HIGH` (e.g., tank/output nearly full)
- `LOW` (e.g., feedstock low)
- `FAULT` (machine fault/stalled state)

Interlock actions (simple):

- disable upstream feed
- disable machine
- mark device alarmed in console

---

## Gameplay Balance

- Central control should improve reliability and scale, not bypass progression.
- Unlock after Tier 2 automation baseline.
- Console and control-capable components should require meaningful materials (steel/plastic/electrical components + chemistry outputs).
- Local machine operation must remain possible without console.
- Keep energy-only HV cable as the cheaper baseline; power+comm cable is a deliberate upgrade path.

---

## Tier 3 Transmission Integration

Recommended plant topology:

1. Multiple generators -> **Power Aggregator**
2. Aggregator output -> **Step-Up Transformer**
3. Step-Up output -> **HV trunk** (`hv_shielded_cable` or `hv_shielded_power_comm_cable`)
4. Remote trunk output -> **Step-Down Transformer**
5. Local machine branches

Control channel policy:

- Only `hv_shielded_power_comm_cable` participates in control-layer traffic.
- `hv_shielded_cable` remains pure power transport.

---

## Phased Delivery

Phase 1:

- telemetry-only read from console for selected machines.

Phase 2:

- write `enabled` + simple `mode` commands.

Phase 3:

- add setpoints and alarm/interlock actions.

Phase 4 (later):

- templates/scenes and richer plant-wide orchestration.

---

## Acceptance Criteria (v1)

- Operator can open one console and see status for multiple machines on cable network.
- Operator can remotely enable/disable supported machines.
- At least one machine supports a writable setpoint.
- Alarmed machines appear clearly in console list.
- Loss of control network triggers predictable safe fallback behavior.
