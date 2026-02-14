# Pipe Striping

Colored stripes label pipe and cable runs **and** split networks. Each stripeable block stores up to three dye indices; only matching signatures connect.

## Connectivity
- Signature = ordered list of 1-3 dyes. Unstriped = empty signature.
- Stripe-capable blocks connect only to neighbors with the same signature. Unstriped blocks connect only to other unstriped blocks.
- Existing domain/tier checks still apply; stripes are an extra gate.

## Applying Stripes
- **Stripe Applicator (handheld):** keep up to three dyes anywhere in your inventory; right-click a stripe-capable pipe/cable to write that signature. Sneak + right-click clears stripes on the targeted block. Survival consumes one of each used dye; Creative is free.
- **Stripe Bench (manual + automatable):** insert a pipe/cable stack, 1-3 dyes, and plastic sheets (1 sheet stripes 4 items). Outputs pre-striped items ready to place. Supports direct player interaction and item automation.

## Rendering
- Stripes render as thin colored bands centered on the side faces (north/south/east/west). End caps stay unchanged.
- Render data comes from the block entity; stripes persist through chunk reloads and saves.

## Suggested Color Legend
- Red: Power / high-energy
- Yellow: Items / logistics
- Light Blue: Fluids
- Green: Bio / organic
- Purple: Control / data
- White: General / unassigned
- Black: Isolated / blocked

## Usage Tips
- Use different signatures for parallel trunks to prevent accidental bridges.
- Standardize stripes: primary = medium, secondary = destination/zone, tertiary = priority.
- Pair with [Pipe Covers](Pipe-Covers) to hide runs while leaving stripes exposed for maintenance.
