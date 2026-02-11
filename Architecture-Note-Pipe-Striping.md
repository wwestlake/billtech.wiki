# Architecture Note: Pipe Striping Connectivity

This note defines how colored stripe patterns interact with pipe/cable connectivity and network formation.

## Goals
- Allow visual lane marking on pipes/cables.
- Prevent cross-connection between differently striped runs while keeping domains/tiers intact.
- Support both handheld edits and automated batch striping.

## Data Model
- Stored on Block Entity and ItemStack NBT: `stripeCount` (0–3) and `stripeColors` (`int[3]`, Minecraft dye indices).
- Derived `stripeSignature` (e.g., a packed short with count + up to 3×4-bit colors) cached on the BE for quick compares.
- BlockState remains unchanged to avoid state explosion; rendering/model data pulls from BE.

## Connectivity Rule
A pipe/cable connects to a neighbor **only if** all are true:
1. Domain/tier compatibility passes (existing logic).
2. Neighbor BE is present and `stripeSignature` matches exactly (count + ordered colors).
3. If either side is unstriped (`stripeCount = 0`), only unstriped neighbors connect.

This splits networks by stripe pattern: different stripes do not merge; unstriped runs remain isolated from striped runs.

## Stripe Updates and Network Rescans
- When stripes change (bench or handheld), recompute `stripeSignature`, invalidate cached connection graph, and trigger neighbor updates so the network splits/merges correctly.
- If a neighbor chunk is unloaded, default to “no connect” until its BE is available to avoid accidental cross-stripe joins.

## Application Paths
- **Stripe Bench (automatable):** Input pipe/cable stack + dyes + plastic sheet. Consumes 1 plastic sheet per 4 items. Writes stripe data to ItemStack NBT; placement copies to BE so signature is known immediately for neighbor checks.
- **Stripe Applicator (handheld):** Writes stripe data directly to the placed BE; uses dyes from inventory; supports 1–3 stripes.

## Rendering
- Baked model reads model data from the BE and draws 1–3 thin longitudinal bands on side quads only. Caps stay unchanged. Rendering is independent from connectivity but uses the same `stripeColors` array.

## Configuration
- Max stripes per pipe (1–3).
- Allow striped↔unstriped connection (default: off).
- Handheld propagation depth (how far flood-fill applies), gate blocks (valves/regulators/filters by default), and client ghost preview toggle.
- Bench options: energy/time cost, per-stripe dye cost, batch size (default 4 per plastic sheet).

## Backward Compatibility
- Existing unstriped pipes continue to connect only with other unstriped pipes. Adding stripes will split networks deterministically based on the signature.
