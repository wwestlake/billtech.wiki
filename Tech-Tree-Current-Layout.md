# Tech Tree (Current Layout)

This is the current BillTech tech tree inferred from:
- implemented block/item recipes in `src/main/resources/data/billtech/recipes`
- implemented machine behavior in `src/main/java/com/billtech/block/entity`
- existing wiki progression notes

Snapshot date: 2026-02-13

## Tier Bands

### Tier 0: Foundations
- Steel Ingot (smelt iron)
- Plastic Sheet (paper + honeycomb)
- Insulated Copper Cable
- Cloth Insulated Copper Cable
- Fluid Pipe / Item Pipe / Gas Pipe
- Tank Block

### Tier 1: Early Power + Fluid Control
- Basic Combustion Generator
- Electric Furnace
- Paper Press
- Pump
- Valve / Check Valve / Flow Meter / Regulator
- Tank Controller
- Oil Extractor
- Coal Pyrolyzer
- Distiller

### Tier 1.5: Methane Branch
- Methane Collector (swamp/mangrove)
- Methane Tank
- Methane Generator
- Gas Pipe backbone

### Tier 2: Chemistry + Advanced Refining
- Grinder + Separator (mineral powders)
- Reactor (acids/bases from powders + water)
- Cracking Tower + Cracking Tower Controller (fractions)

### Tier 2+: Logistics + Automation + Network UX
- Item Controller
- Recipe Encoder
- Auto Crafter
- Pipe Cover / Stripe Applicator / Stripe Bench (network organization layer)

## Main Progression Paths

### Path A: Early Reliable Energy
1. `steel_ingot` + `plastic_sheet`
2. `insulated_copper_cable`
3. `basic_combustion_generator`
4. optional methane route for renewable baseline power

### Path B: Fluid Industry
1. `fluid_pipe` + `tank_block`
2. crude oil source: `coal_pyrolyzer` or `oil_extractor`
3. `distiller` for light/heavy/sludge
4. fluid control components (pump/valve/regulator/flow meter)
5. `cracking_tower_controller` for fraction splitting

### Path C: Inorganic Chemistry
1. `grinder` + `separator`
2. mineral powders (`silica`, `lime`, `alumina`, `iron_oxide`, `sodium_salt`, `soda_ash`, `sulfur`, `phosphorus`, `slag`)
3. `reactor` + water
4. acids/bases (`sulfuric`, `hydrochloric`, `phosphoric`, `sodium_hydroxide`, `limewater`)
5. supports plastics/refining/future synthesis

### Path D: Item Network + Automation
1. `item_pipe`
2. `item_controller`
3. `recipe_encoder`
4. `auto_crafter`
5. network readability: covers + striping

## Unlock Graph (Current)

```mermaid
graph TD
  steel[Steel Ingot]
  plastic[Plastic Sheet]
  cable[Insulated Copper Cable]
  cloth[Cloth Insulated Cable]
  tank[Tank Block]
  fpipe[Fluid Pipe]
  gpipe[Gas Pipe]
  ipipe[Item Pipe]

  steel --> cable
  plastic --> cable
  steel --> gpipe
  steel --> tank
  steel --> fpipe
  steel --> ipipe

  cloth --> gen[Basic Combustion Generator]
  tank --> gen

  cable --> efurnace[Electric Furnace]
  steel --> efurnace

  cable --> paper[Paper Press]
  steel --> paper

  cable --> pump[Pump]
  steel --> pump
  steel --> valve[Valve]
  steel --> cvalve[Check Valve]
  steel --> meter[Flow Meter]
  steel --> reg[Regulator]
  tank --> reg
  cable --> tankctrl[Tank Controller]
  tank --> tankctrl

  cable --> oil[Oil Extractor]
  steel --> oil

  efurnace --> pyro[Coal Pyrolyzer]
  steel --> pyro

  cable --> dist[Distiller]
  steel --> dist
  tank --> dist

  gpipe --> mcollect[Methane Collector]
  steel --> mcollect
  steel --> mtank[Methane Tank]
  cable --> mgen[Methane Generator]
  mtank --> mgen

  steel --> grinder[Grinder]
  cable --> sep[Separator]
  steel --> sep

  efurnace --> reactor[Reactor]
  fpipe --> reactor
  steel --> reactor

  steel --> ctower[Cracking Tower]
  dist --> ctctrl[Cracking Tower Controller]
  cable --> ctctrl
  steel --> ctctrl

  cable --> itemctrl[Item Controller]
  steel --> itemctrl
  cable --> encoder[Recipe Encoder]
  plastic --> encoder
  cable --> autocrafter[Auto Crafter]
  steel --> autocrafter

  plastic --> stripebench[Stripe Bench]
  plastic --> pipecover[Pipe Cover]
```

## Practical Gate Suggestions For In-Game Tech Tree UI

- Show a node as **Unlocked** when crafted once.
- Show a node as **Operational** when placed and used once (or when first output produced).
- For process nodes (Distiller/Reactor/Separator), include fluid/item output badges as sub-icons.
- Keep branches color-coded:
  - Orange: energy
  - Blue: fluids/gases
  - Green: chemistry
  - Gray: logistics/automation
