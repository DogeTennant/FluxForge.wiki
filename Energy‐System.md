# Energy System

FluxForge uses a custom energy system based on **FE (Flux Energy)**. Understanding how energy flows is key to building an efficient setup.

---

## Core Concepts

### Per-Machine Buffers

Every machine in FluxForge has its own internal energy buffer. Energy does not teleport across a network instantly - it flows from producers into consumer buffers each tick at a configurable transfer rate.

| Machine | Buffer Capacity | Transfer Rate |
|---------|----------------|---------------|
| Generator | 1000 FE | 50 FE/tick |
| Solar Panel | 300 FE | 20 FE/tick |
| Battery | 5000 FE | 100 FE/tick |
| Consumer machines | 500 FE | Received from network |

### Energy Flow

Each tick, the following happens per network:

1. **Generators and solar panels produce** FE into their own buffers
2. **Generators push** energy out to consumer machines, split evenly across all machines that need it
3. **Batteries supplement** if generators cannot fully supply the consumers
4. **Excess energy** goes into batteries for storage
5. **Consumer machines execute** their function when their buffer has enough energy

This means more machines connected to one generator will drain it faster. A single generator powering 10 miners will burn through coal much quicker than one powering a single miner.

---

## Conduits

Conduits are **copper grate blocks**. They carry no energy themselves - they simply define which machines are part of the same network.

- Place conduits between machines to connect them
- Conduits can route in any direction including vertically
- Hold **Shift** while placing to place conduits adjacent to each other
- Breaking a conduit splits the network - each side keeps its own machine buffers intact

### Network Detection

When you place or break a conduit or machine, FluxForge automatically recalculates the network using a flood-fill algorithm. Two machines are on the same network if there is any path of conduits and machines connecting them.

---

## Batteries

Batteries are high-capacity energy buffers (5000 FE). They serve two purposes:

- **Absorbing excess energy** from generators when no consumers need it
- **Supplementing consumers** when generators cannot produce fast enough

A battery connected to a generator will gradually fill up. When consumers are connected and drawing more than the generator produces per tick, the battery steps in to cover the difference.

---

## Checking Energy

Right-click any machine without a wrench to see its current energy in chat. Right-click with the **Flux Wrench** to open the full GUI showing the buffer level and other stats.

For conduits, right-clicking shows the total available energy across all generators and batteries on that network.

---

## Configuration

All energy values are configurable in `config.yml`:

```yaml
machines:
  generator:
    production-per-tick: 10    # FE produced per second
    max-buffer: 1000           # Maximum FE the generator can hold
    transfer-rate: 50          # Maximum FE pushed to network per tick
    coal-ticks: 80             # Burn time of one coal in ticks
  solar-panel:
    production-per-tick: 3
    max-buffer: 300
    transfer-rate: 20
  battery:
    max-buffer: 5000
    transfer-rate: 100
  electric-furnace:
    energy-cost: 50
  miner:
    energy-cost: 100
  mob-grinder:
    energy-cost: 75
  item-sorter:
    energy-cost: 10
  charging-station:
    charge-rate: 10
```