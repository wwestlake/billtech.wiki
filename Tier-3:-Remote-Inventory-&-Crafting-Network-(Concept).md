# Tier 3: Remote Inventory & Crafting Network (Concept)

> **Status:** Concept / Tier 3–4 planning  
> **Design Goal:** Let players access and craft from a distributed storage system **remotely**, while keeping Minecraft *physical* and *balanced* through range, bandwidth, and power constraints.

---

## Overview

In Tier 3 (and beyond), BillTech introduces a **Remote Inventory & Crafting Network**: a high-cost computer + adapters + network backbone that can **index** and **access** inventories across your base (and eventually across regions).

This system is designed to work with:

- Vanilla inventories (chests, barrels, shulkers, etc.)
- BillTech storage blocks (Tier 2+)
- Other Fabric mods that expose inventories via Fabric API interfaces

Remote access is powerful — but not magic:
- Items are **not teleported into your inventory**
- Crafting and transfers are limited by **compute**, **bandwidth**, **range**, and **power**
- The system requires real infrastructure (adapters, links, relays, and endpoints)

---

## Core Blocks & Items

### 1) BillTech Computer
The brain of the system.

**Responsibilities**
- Index inventories connected to the network
- Provide search + request UI
- Schedule crafting jobs
- Enforce constraints (range, bandwidth, compute, power)

**Key Stats**
- **Compute Rating** (limits query speed + crafting jobs)
- **Power Draw** (idle + active operations)
- **Network Ports / Upgrade Slots** (expand capabilities)

---

### 2) Inventory Adapter
A small block attached to any inventory to make it visible to the network.

**Attachable To**
- Chest, barrel, shulker box
- BillTech storage blocks
- Modded inventories that implement Fabric inventory interfaces

**Key Stats**
- **Throughput** (items per tick / operations per tick)
- **Latency** (delay to fulfill requests)
- **Range Contribution** (how far it can link without relays)

---

### 3) Network Backbone
The physical network layer that connects everything.

Possible implementations (one or more may exist):
- **Tier 3 Cables**
- **Wireless Relays / Towers** (expensive, infrastructure-heavy)
- **Network Nodes** (repeaters for long-distance links)

---

### 4) Remote Terminal (Optional UI Block)
A convenience interface that lets you access the computer UI from another location.

- Requires network connection
- Might have reduced capabilities unless upgraded

---

## How It Works

### Step 1 — Connect Storage
Attach an **Inventory Adapter** to each storage block you want in the network.

### Step 2 — Build the Network
Connect adapters to the **BillTech Computer** using the backbone (cables/relays).

### Step 3 — Index
The computer scans connected adapters and builds an **Index**.

> Indexing is an *operation* and consumes power and compute.  
> A large base requires ongoing indexing to stay current.

### Step 4 — Search & Request
From the computer UI (or remote terminal), you can:
- Search items across all connected inventories
- Request items to an endpoint (Output Hatch / Delivery Node)
- Queue crafting jobs (if enabled)

---

## Balancing Constraints (The Point of the System)

### 1) Range Limit
Remote access has a maximum range.

- Base range is limited (local base / campus scale)
- Relays extend range
- Hard caps exist unless higher-tier infrastructure is built

**Design Intent**
- Encourage building relay networks
- Prevent “global inventory” too early

---

### 2) Bandwidth Limit
The network can only move so much at once.

Examples:
- Max items transferred per tick
- Max active transfer operations
- Max concurrent crafting jobs

**Design Intent**
- Stop “instant warehouse dump”
- Make scaling require infrastructure

---

### 3) Compute Limit
The computer has finite compute.

Compute is consumed by:
- Indexing
- Searching large inventories
- Scheduling crafting trees
- High-frequency operations

**Design Intent**
- A bigger system needs better computers or more computers

---

### 4) Power Cost
Everything costs energy.

- Computer idle draw
- Indexing draw spikes
- Transfer operations draw
- Crafting jobs draw

**Design Intent**
- Makes remote logistics a true Tier 3 upgrade, not a free convenience

---

### 5) Physical Delivery (No Pocket Teleporting)
Requests do **not** spawn into your inventory.

Items must be delivered to:
- **Output Hatch**
- **Delivery Station**
- **Robot Runner Dock** (Tier 2+ logistics)
- **Item Pipe Endpoint**

**Design Intent**
- Keeps logistics meaningful
- Makes the factory feel alive

---

## Remote Crafting (Tier 3+)

If enabled, the system supports **remote crafting jobs**:

- You select a recipe
- The network reserves ingredients
- The job executes over time
- Outputs arrive at a chosen endpoint

Crafting is limited by:
- Compute
- Bandwidth
- Power
- Availability (missing ingredients stalls the job)

---

## UI Concepts

Computer UI should emphasize:
- **Total Available** vs **Reserved** vs **In Transit**
- Network health (power, bandwidth usage, compute usage)
- Connected endpoints
- Index freshness (stale vs current)

---

## Failure Modes (Fun, Not Cruel)

- **Stale Index:** UI shows “ghost availability” until reindexed
- **Overloaded Network:** transfers slow; queues grow
- **Power Brownout:** jobs pause safely (no item loss)
- **Disconnected Adapter:** items vanish from index until restored

---

## Progression & Tier Placement

This is a **high-cost** system intended for late Tier 3 and beyond.

Prerequisites likely include:
- Stable Tier 2 power
- Advanced components (circuits, lenses, high-tier metals or polymers)
- Logistics foundation (pipes, machines, storage, possibly robots)

---

## Notes

This page describes *concept direction*, not final numbers.  
Exact ranges, transfer rates, and power costs will be tuned during playtesting.

---
```0