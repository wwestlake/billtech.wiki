# UI Side Configuration (Tech Reborn Style)

This page defines the standard Bill Tech UI flow for side configuration. The goal is to keep machine interaction familiar (normal Minecraft container UI), while providing a consistent, discoverable way to configure side I/O.

## Normal Machine UI (Default)
- Right-click opens the normal machine UI.
- Input/output slots behave like standard Minecraft containers.
- Players drag items into input slots from their inventory.
- Output slots behave normally.
- Fluid slots are display-only but still represent the machine's fluid I/O.

## Config Mode Toggle
- A small icon/button on the left toggles the UI into Config Mode.
- The layout remains the same, but the slots that can be configured are highlighted.
- In Config Mode, clicks on highlighted slots open the Side Selection Dialog for that transport type (items, fluids, or power).
- Config Mode is not for moving items; it is for I/O configuration only.

## Side Selection Dialog
- Shows a cube diagram of the block.
- The front face is centered.
- Left/right/top/bottom/back faces are shown around it, matching the player-facing view.
- Clicking a face cycles that side's mode for the selected transport.

### Color Key
- Input: Blue
- Output: Red
- Both: Green
- None: Gray

## Transport Types
- Items
- Fluids
- Power

Each machine exposes only the transports it supports (e.g., pumps expose fluids + power, no items).

## Notes
- The UI flow is slot-driven: you click the slot to configure its transport side behavior.
- This keeps the normal machine UI intact and familiar.
