# Flow Meter

The Flow Meter is a thin, black pipe segment that measures live fluid flow.

## Placement
- Place it in-line with pipes (it connects like a normal pipe).
- It behaves as a pipe node and can sit between any pipe segments.

## Display Controls
- **Right-click**: rotate which face shows the display
- **Shift + Right-click**: flip arrow direction

## What It Shows
- **Arrow** indicates flow direction (user-configurable)
- **Text** shows live rate in **mB/t**

## Redstone Output
- Emits a comparator signal based on flow rate:
  - 0–15 scale per tick (max 15)

## Notes
- Display face does not affect actual flow.
- The arrow is for readability only.
