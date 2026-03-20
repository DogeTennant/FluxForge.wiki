# Machines

FluxForge includes 8 placeable machines plus the Flux Jetpack. All machines are crafted items that can be placed and broken without losing their type — the machine registry tracks them by location.

---

## Flux Wrench

Not a machine itself, but essential for interacting with them. Craft it from gold ingots and a stick. Right-click any machine while holding the wrench to open its GUI.

---

## Generator

**Block:** Furnace  
**Buffer:** 1000 FE  
**Fuel:** Coal, Charcoal, Coal Blocks

The generator is your primary power source. Right-click it with fuel to add it, or right-click empty-handed to see status. The generator produces 10 FE per second while it has fuel and its buffer is not full.

| Fuel | Burn Time |
|------|-----------|
| Coal | 80 seconds |
| Charcoal | 40 seconds |
| Coal Block | 720 seconds |

---

## Solar Panel

**Block:** Daylight Detector  
**Buffer:** 300 FE  
**Produces:** 3 FE/second during daylight with sky access

A passive power source that requires no fuel. Place it where it has a clear view of the sky. It stops producing at night and underground. Best used as a supplement to generators rather than a primary source.

---

## Battery

**Block:** Iron Block  
**Buffer:** 5000 FE

Stores energy from generators and releases it to consumers when needed. Batteries are essential for running high-demand machines overnight when solar panels are offline, or for smoothing out power spikes from multiple machines drawing at once.

---

## Electric Furnace

**Block:** Blast Furnace  
**Energy Cost:** 50 FE per smelt

Smelts items using FE instead of fuel. Open it with the wrench, then drag a smeltable item from your inventory onto the smelt button. It will smelt as many items as your current energy buffer allows in a single click. Supports all vanilla furnace recipes.

---

## Miner

**Block:** Piston  
**Energy Cost:** 100 FE per block  
**Default state:** Disabled

Automatically mines blocks directly below it, one block per second. Toggle it on or off using the wrench GUI. The miner skips air, water, lava, and bedrock. Drops appear at the miner's location, making it easy to collect with hoppers. Only consumes energy when it actually mines a block.

---

## Mob Grinder

**Block:** Spawner  
**Energy Cost:** 75 FE per kill  
**Radius:** 8 blocks (configurable)  
**Default state:** Disabled

Kills one hostile mob within range each second. Toggle it on or off using the wrench GUI. Loot drops naturally at the mob's location. Only consumes energy when a mob is actually killed. Works with any hostile mob within range.

---

## Item Sorter

**Block:** Hopper  
**Energy Cost:** 10 FE per operation

Automatically moves items from a source chest to configured destination chests based on material filters. Both the source and destination chests must be physically adjacent to a block on the same conduit network as the sorter.

### Setup

1. Right-click with the wrench to open the GUI
2. Click **Source Chest** and right-click a chest to set your input
3. Click **Filters**, then **Add Filter**
4. Type a material name in chat (e.g. `IRON_ORE`)
5. Right-click a destination chest

You can add multiple filters sending different items to different chests. Click any existing filter in the filters GUI to remove it.

---

## Charging Station

**Block:** Lodestone  
**Charge Rate:** 10 FE per second

Charges the Flux Jetpack (and any future chargeable items). Open it with the wrench and drag a jetpack into the charging slot. The station draws energy from its own buffer, which fills gradually from the network like any other consumer machine.

---

## Flux Jetpack

**Slot:** Chestplate  
**Capacity:** 1500 FE  
**Drain:** 1 FE per second while active

The Flux Jetpack is worn in the chestplate slot. Once equipped and charged, double-tap space to activate flight. Double-tap again to deactivate - you will glide down slowly with Slow Falling. If the charge runs out mid-flight, Slow Falling is applied automatically.

The current charge level is always visible in the item's lore. Charge it at a Charging Station connected to your energy network.
