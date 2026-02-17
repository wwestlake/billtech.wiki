# Machine Upgrades

Source of truth for this page is current code in `src/main/java`.

## Upgrade Items (Current)
- Speed Upgrade: `Upgrade Base + Redstone`
- Power Upgrade: `Upgrade Base + Blaze Rod`
- Energy Upgrade: `Upgrade Base + Ender Pearl`
- Storage Upgrade: `Upgrade Base + Chest`
- Multi-Kill Upgrade: `Upgrade Base + Ender Pearl`
- Yield Upgrade: `Upgrade Base + Emerald`

## Machine Coverage (Current Code)
- Basic Combustion Generator (Tier 1 page exists): `Energy` upgrade only.
- Electric Furnace (Tier 1): `Speed`, `Power`, `Energy`.
- Separator (machine exists in code; tier page not present): `Speed`, `Power`, `Energy`.
- Essence Extractor (new machine, tier not finalized in wiki): `Speed`, `Multi-Kill`, `Yield`.

## Tier Summary
- Tier 1: Upgrade support is present on multiple machines (Basic Combustion Generator, Electric Furnace; Separator is implemented in code and uses upgrade slots).
- Tier 2: No Tier 2 machine is currently wired to upgrade inventory in code.
- Tier 3: No Tier 3 machine is currently wired to upgrade inventory in code.

## Notes
- `Storage Upgrade` is registered and craftable, but currently not consumed by any machine logic.
- Multi-Kill and Yield are currently extractor-specific.
- If new machines add upgrades, update this page and the per-machine wiki page in the same change.
