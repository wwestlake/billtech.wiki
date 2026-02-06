# Architecture Rules (Stable Decisions)

This page captures stable decisions that affect architecture and gameplay. These are meant to prevent regressions and keep behavior consistent as the mod grows.

## Core Units
- 1 bucket = 1000 mB.
- One Bill Tech tank holds 10 buckets (10,000 mB).

## Placement and Facing
- Machines face the player when placed.
- Default flow direction is left-to-right from the player's point of view (input on the player's left, output on the player's right).
- Actual I/O is still configurable via side configuration.

## Machine Interaction
- All machines open a UI on right-click.
- No direct "click-to-insert" item behavior on blocks.
- Items are placed via UI slots only.
- If a block is added, it must ship with a recipe at the same time.

## Side Configuration
- Side I/O is configurable for any transport a machine supports.
- Transport types: items, fluids, power.
- Configuration UI follows the Tech Reborn-style flow.

## Content Boundaries
- No worldgen ores or new naturally generated blocks.
- New materials are derived from vanilla materials via machines and processes.

## Configuration
- Values are expected to be configurable via `billtech.json`.
- When defaults change, configurations should be updated or migrated.
