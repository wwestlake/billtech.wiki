> **Status: Legacy / Superseded**

# Automation Alley

Automation Alley is the reference guide for plant-scale machine automation in Bill Tech.

## Design Goals
- One automation model for all machines.
- Consistent telemetry fields for status and diagnostics.
- Standard remote control semantics (`enabled/disabled`) across machines.
- Keep local manual operation valid when no automation network is present.

## Unified Machine Contract
Machines should expose shared automation status through `MachineStatusAccess`:
- Energy stored/capacity
- Input/output fluid buffer usage
- Process progress and max
- Runtime state (`IDLE`, `RUNNING`, `DISABLED`, `NO_POWER`, `OUTPUT_FULL`, `NO_WORK`, `BLOCKED`, `ERROR`)
- Remote-control support + enabled state

Machines that accept remote start/stop should implement `RemoteControllable`.

## Runtime State Meaning
- `IDLE`: machine is ready but not actively processing.
- `RUNNING`: machine is actively processing.
- `DISABLED`: intentionally disabled by remote control.
- `NO_POWER`: cannot run due to insufficient power.
- `OUTPUT_FULL`: blocked because output buffer is full.
- `NO_WORK`: no valid input/target/work item found.
- `BLOCKED`: blocked by a transport/routing side condition.
- `ERROR`: invalid machine state/configuration.

## Instrumentation Standard
Each automatable machine should report:
1. Runtime state
2. Progress ratio (`progress/max`)
3. Power ratio (`stored/capacity`)
4. Input capacity remaining
5. Output capacity remaining
6. Remote-enabled flag

## Control Standard (v1)
- Remote control is a single safe toggle:
  - `enabled = true`: machine can run normally.
  - `enabled = false`: machine stops process progression and idles safely.
- Emergency/safety paths always override remote enable.

## Rollout Plan
1. Add shared telemetry/control contract to every machine BE.
2. Add machine-interface blocks that publish telemetry and apply control writes.
3. Bind interface blocks to plant control UI list.
4. Add PLC rule engine for conditional start/stop and interlocks.

## Current State
- Shared status contract supports process/runtime/remote fields.
- Essence Extractor is the reference machine for remote enable + runtime state reporting.
- Remaining machines should be migrated to the same contract incrementally.

