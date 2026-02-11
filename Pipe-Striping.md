# Pipe Striping

Pipe striping lets you label pipes with colored longitudinal stripes without crafting new pipe blocks. Stripes are cosmetic overlays synced to all players.

## Stripe Applicator
- Handheld tool that paints stripes; consumes dye items from inventory.
- Modes: 1–3 stripes; sneak + use to cycle stripe count.
- Color selection: scroll wheel with tool in hand; sneak + scroll switches which stripe channel you're editing.
- Apply: right-click a pipe face to stripe all connected pipe segments of the same type; propagation stops at valves, regulators, filters, or chunk borders (configurable).
- Preview: ghost stripes render while aiming; stripes apply on release.
- Clear: use with no dye selected or apply soap to remove stripes.

## Color Legend (Suggested)
- Red: Power/high-energy lines
- Yellow: Item/logistics lines
- Light Blue: Fluids/liquids
- Green: Bio/organic
- Purple: Data/control signals
- White: Unassigned/general
- Black: Shutdown/blocked line

## Rendering Notes
- Stripes run lengthwise on the side quads only, leaving pipe caps unchanged.
- Stripes stay attached through block updates, chunk reloads, and server restarts.
- Stripes are purely visual; they do not affect connectivity, throughput, or domains.

## Crafting
```
Brush + Iron Nugget + Redstone Dust + Any Dye (shapeless) -> Stripe Applicator
Initial dye sets the tool's first stripe color.
```

## Configuration
- Max stripes per pipe (1–3).
- Propagation depth: whether painting crosses chunk borders.
- Gate blocks: which blocks stop propagation (valves, filters, regulators by default).
- Allow dimension-crossing via portals (off by default).
- Client toggle for ghost preview.

## Usage Tips
- Use triple stripes at junctions: primary = line type, secondary = destination/zone, tertiary = pressure/priority.
- Pair with [Pipe Covers](Pipe-Covers) on visible runs to hide pipes but leave stripes exposed on maintenance sides.
- Document your legend near controllers using frames containing striped sample pipes.
