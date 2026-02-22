# Automation Requirements (v2)

This is the canonical requirements document for Bill Tech automation.

It supersedes these as primary authority:
- `Automation-Alley`
- `Plant-Control-Spec-v1`
- `Redstone-Pipe-Spec`
- `Redstone-Pipe-Network`

Those pages remain valid as design context and implementation notes.

---

## 1. Scope and Goals

Automation must support plant-scale operation with:
- central monitoring
- remote machine control
- predictable fail-safe behavior
- phased progression from simple control to PLC-style orchestration

Local machine operation must always remain possible without automation network components.

---

## 2. Canonical Machine Contract

All panel-enabled machines must implement:
- `MachineStatusAccess`
- `RemoteControllable` (if machine can be safely started/stopped remotely)

Required telemetry fields:
- `energy_stored`, `energy_capacity`
- `fluid_in_stored`, `fluid_in_capacity`
- `fluid_out_stored`, `fluid_out_capacity`
- `process_progress`, `process_max`
- `runtime_state`
- `supports_remote_control`, `remote_enabled`

`runtime_state` enum values:
- `IDLE`
- `RUNNING`
- `DISABLED`
- `NO_POWER`
- `OUTPUT_FULL`
- `NO_WORK`
- `BLOCKED`
- `ERROR`

Runtime state must be deterministic and based only on current machine conditions.

---

## 3. Remote Control Requirements

Baseline commands (all remote-capable machines):
- `enabled` (`true`/`false`)

When `enabled=false`:
- process progression must stop
- machine must not consume recipe inputs for active work
- safety and passive transport behaviors may continue if explicitly intended (document per machine)

Future command slots (optional per machine):
- `mode` (enum)
- `setpoint` (integer)

Command priority:
1. local safety trip / hard stop
2. remote command
3. local default logic

---

## 4. Network and Addressing Requirements

Tier 3 control traffic rides on the communication-capable HV cable tier.

Device identity requirements:
- `device_id` (stable unique ID)
- `display_name` (player-defined label)
- `machine_type`
- `network_id` (segment identity)

Refresh/update targets:
- telemetry publish interval target: every 10 ticks
- command application: next server tick after receipt

Control-loss policy:
- each device declares fallback mode: `HOLD`, `STOP`, or `LOCAL_ONLY`
- fallback must be predictable and visible in UI

---

## 5. UI and Operator Experience Requirements

Central control UI must provide:
- discovered device list for selected network
- per-device runtime state and online/offline status
- power and process visibility
- alarm/fault visibility
- remote enable/disable action

Machine detail view must provide:
- machine name + type + ID
- live telemetry values
- writable controls supported by that machine
- validation feedback for rejected writes

Alarm classes (minimum):
- `HIGH`
- `LOW`
- `FAULT`

---

## 6. PLC and Process Control Requirements

PLC device requirements (phase-gated):
- evaluate conditions from machine telemetry
- execute actions on target devices
- support ordered step sequences
- support interlocks and permissives

Minimum condition set:
- runtime state equals/does not equal
- numeric threshold (`<`, `<=`, `>`, `>=`)
- boolean flag state
- timer elapsed

Minimum action set:
- set remote enabled true/false
- set mode (if supported)
- set setpoint (if supported)
- raise operator alarm

Minimum sequencing features:
- step enter condition
- step timeout
- on-timeout fallback action

---

## 7. Machine Capability Matrix Rules

Every automatable machine must document:
- remote controllable: yes/no
- supported commands
- telemetry fields beyond baseline
- safe fallback mode
- alarm mapping rules

No hidden behavior: unsupported commands must return explicit validation errors.

---

## 8. Performance and Reliability Requirements

Server safety targets:
- no per-tick full-world scans for control discovery
- bounded network recompute when topology changes
- no unbounded recursion in network graph processing

Consistency targets:
- telemetry values must be server-authoritative
- UI state must converge after chunk load and reconnect
- remote command writes must be idempotent

---

## 9. Gameplay and Progression Requirements

Progression intent:
- local/manual operation first
- centralized control unlocked in Tier 3
- PLC orchestration after baseline control network is established

Balance requirements:
- automation improves scale and reliability, not free resource generation
- control components require meaningful Tier 3 materials
- redstone remains useful; automation is an upgrade path, not replacement

---

## 10. Phased Delivery and Acceptance Criteria

Phase A: Unified machine instrumentation
- all panel machines expose baseline telemetry + runtime states
- remote-capable machines support `enabled`
- acceptance: status panel shows consistent fields across machine families

Phase B: Control network + console
- device discovery and live status list
- remote enable/disable from console
- acceptance: operator can stop/start multiple machines remotely

Phase C: Commands and alarms
- mode/setpoint support where meaningful
- alarm surfacing in central UI
- acceptance: at least 3 machine families support writable advanced controls

Phase D: PLC sequencing
- condition/action rules and step execution
- timeout and interlock handling
- acceptance: at least one multi-machine process can run unattended with stable recovery behavior

---

## 11. Implementation Notes

Use existing contracts and patterns already in repo:
- `MachineStatusAccess`
- `RemoteControllable`
- machine menu/status sync pattern in `MachineMenuBase` and `MachineStatusData`

Prefer incremental rollout by machine family and validate each family in-world before moving to the next.

---

## 12. Architecture Model: Display Wall, Cards, PLC, and Storage-First Flow

This section defines the intended player-facing automation model.

### 12.1 Multiblock Display Wall

Requirements:
- screen blocks can be tiled into one logical display surface
- one `Screen Controller` manages the assembled wall
- adding/removing screen blocks updates the active display area dynamically
- controller UI can be opened from any attached screen block face

### 12.2 Card-Based Identity and Binding

Requirements:
- an `ID Card Writer` creates a matched machine card pair
- one card is installed in a machine-side interface block
- one card is installed in a control panel or PLC
- communication target is the shared card identity (`card_id`)

Rules:
- machines are not required to store control identity directly
- machine-side interface blocks are the addressable endpoints
- multiple interfaces may attach to one machine position when physically valid

### 12.3 Combined Power + Data Transport

Requirements:
- power and control messages share the Tier 3 HV power+communication cable path
- telemetry and commands are routed by `network_id` + `card_id`
- loss of cable path causes deterministic fallback per device policy

### 12.4 Panel and PLC Access

Requirements:
- control panels list machine interfaces by inserted cards
- PLC blocks are also accessible from panel/display context
- PLC programs can read machine telemetry and write allowed commands
- command writes must use the same validation rules as direct machine UI writes

### 12.5 Storage-First Process Orchestration

Requirements:
- machines source inputs from shared storage/item-fluid network
- machines return outputs to shared storage/item-fluid network
- process sequencing is defined by demand/availability and PLC rules, not rigid physical machine order

Operational rules:
- machines request only needed inputs for current recipe/process state
- output commit must fail safely when destination storage is full/unavailable
- PLC logic should coordinate start/stop and setpoints to avoid network thrash

### 12.6 Acceptance Criteria for This Model

- player can assemble a larger display wall from screen blocks and view one unified control UI
- player can bind machine interfaces using matched card pairs
- panel can control and monitor bound machines over combined power+data cable network
- PLC can start/stop at least two different machine families via card-addressed interfaces
- a multi-step process can run with shared storage as source/sink without hard-wired machine sequence

---

## 13. Implementation Backlog (Execution Plan)

This is the actionable build plan for implementing the architecture in Section 12.

### 13.1 Global Completion Gate

No machine automation feature is considered complete unless:
- machine has status telemetry in central panel
- machine supports remote start/stop through control path
- machine behavior under control-loss is documented and tested

Exception:
- pure infrastructure blocks (pipes, cables, passive tanks, meters) may be non-controllable, but must be explicitly documented as infrastructure-only.

### 13.2 Current Baseline Audit (already true)

Machine panel family with `MachineStatusAccess` and `RemoteControllable`:
- Basic Combustion Generator
- Coal Pyrolyzer
- Control Conductor Pad
- Cracking Tower Controller
- Distiller
- Electric Furnace
- Essence Extractor
- Methane Collector
- Methane Generator
- Oil Extractor
- Paper Press
- Reactor
- Separator
- Steam Boiler
- Steam Engine
- Steam Generator
- Tesla Coil

Backlog note:
- non-panel machine-like blocks must be reviewed for inclusion in the control ecosystem (`AutoCrafter`, `Pump`, `TankController`, and similar process-adjacent blocks).

### 13.3 Epic A: Display Wall System

Deliverables:
- `DisplayScreenBlock` (tileable panel block)
- `DisplayWallControllerBlock` + block entity
- multiblock assembly detection and resize handling
- single unified UI rendered across dynamic wall size

Acceptance:
- wall merges/splits correctly during block changes
- any screen block on wall opens the same controller session

### 13.4 Epic B: Card Identity and Interface Layer

Deliverables:
- `MachineCardWriter` machine
- card item(s): machine card pair with shared `card_id`
- `MachineInterfaceBlock` (adjacent to machine, stores card and exposes addressable endpoint)
- interface-to-machine adapter logic for telemetry and command forwarding

Acceptance:
- paired cards can bind panel/PLC endpoint to machine interface
- interface reports online/offline and target validity

### 13.5 Epic C: Power+Data Network Messaging

Deliverables:
- control message channel on HV power+comm cable network
- addressing by `network_id` + `card_id`
- server-authoritative registry for active interfaces and controllers
- loss/rejoin handling with safe fallback transitions

Acceptance:
- command round trip succeeds across cable path
- network split/merge updates device availability predictably

### 13.6 Epic D: Control Panel UX

Deliverables:
- device list UI (from installed cards)
- machine detail page (status + allowed commands)
- alarm surfaces (`HIGH`, `LOW`, `FAULT`)
- remote enable/disable actions

Acceptance:
- operator can monitor and control multiple machines from one panel
- invalid commands return visible validation messages

### 13.7 Epic E: PLC Runtime

Deliverables:
- PLC block + program storage
- condition/action evaluator
- step-sequence engine with timeout/interlock support
- panel integration for PLC edit/monitor

Acceptance:
- PLC can start/stop machines by card target
- at least one end-to-end process recipe chain runs unattended

### 13.8 Epic F: Storage-First Orchestration

Deliverables:
- machine input request/claim semantics for shared storage
- safe output commit semantics to storage network
- anti-thrash controls for high-contention machine fleets

Acceptance:
- machines can be placed without strict physical sequence
- process flow remains stable under load and partial shortages

### 13.9 Machine Control Expansion Checklist

For each additional automatable machine/block, complete:
1. implement/adapt `MachineStatusAccess` telemetry
2. implement/adapt `RemoteControllable` command path
3. define fallback policy (`HOLD`/`STOP`/`LOCAL_ONLY`)
4. expose through interface card binding
5. verify panel + PLC command/control behavior
6. add/update wiki machine capability matrix entry

### 13.10 Build Order Recommendation

1. Epic B (Card + Interface), minimal vertical slice with one machine
2. Epic C (network message path), enable remote toggle through interface
3. Epic D (panel list/detail) for multi-machine control
4. Epic E (PLC core) with simple conditions/actions
5. Epic A (display wall) for final operator experience
6. Epic F (storage-first orchestration hardening)

---

## 14. Telemetry Transport Policy (Hybrid Pull/Push)

Automation telemetry uses a hybrid transport model:
- pull for detailed views and deterministic reads
- push for state/alarm transitions
- periodic compact updates for liveness and trend visibility

### 14.1 Pull Telemetry (On-Demand Snapshot)

Used for:
- panel machine detail view
- PLC rule evaluation reads
- diagnostic tools

Payload content:
- full baseline telemetry (`MachineStatusAccess` fields)
- machine-specific telemetry extensions

Behavior:
- request/response, server-authoritative
- no background spam required for full detail access

### 14.2 Push Telemetry (Event-Driven)

Must publish immediately on:
- runtime state transitions
- alarm transition on/off (`HIGH`, `LOW`, `FAULT`)
- remote enabled flag changes
- interface bind/unbind and online/offline transitions

Purpose:
- fast operator feedback
- fast PLC reaction to critical events

### 14.3 Periodic Telemetry (Heartbeat + Delta)

Periodic policy:
- heartbeat every 20 ticks
- forced compact delta at least every 100 ticks

Delta triggers:
- publish early when key gauge changes exceed threshold (default 5 percent of capacity)
- always include monotonic sequence/version for ordering

Default compact fields:
- `online`
- `runtime_state`
- `remote_enabled`
- `energy_stored`, `energy_capacity`
- `process_progress`, `process_max`
- `alarm_mask`

### 14.4 Telemetry Classes

Class A: Static capabilities (publish on bind and capability change)
- machine type
- command support matrix
- capacities
- fallback mode

Class B: Event/state tags (event-driven push)
- runtime state
- alarms
- remote enabled
- online/offline

Class C: Gauges/process values (pull + periodic delta)
- energy, buffers, progress, setpoints

### 14.5 Network and Reliability Rules

- telemetry is server-authoritative
- clients/controllers must tolerate out-of-order packet arrival using sequence/version checks
- on heartbeat timeout, endpoint transitions to `offline` and applies fallback policy
- full snapshot pull must resynchronize state after reconnect/chunk load

### 14.6 Acceptance Criteria

- panel reflects runtime/alarm changes without waiting for manual refresh
- PLC can react to push events within one update cycle
- periodic updates remain stable with large machine counts
- reconnecting controller can restore accurate state from snapshot pull
