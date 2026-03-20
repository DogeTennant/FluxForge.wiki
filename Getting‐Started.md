# Getting Started

FluxForge adds an industrial tech progression to your Minecraft server. This page covers everything you need to know to go from a fresh install to your first working energy network.

---

## Installation

1. Download the latest `FluxForge.jar` from the [Releases](https://github.com/DogeTennant/FluxForge/releases) page
2. Place it in your server's `plugins/` folder
3. Restart the server

FluxForge will create a `plugins/FluxForge/` folder containing:

- `config.yml` — main configuration
- `fluxforge.db` — SQLite database (created automatically)
- `translations/` — language files

No additional setup is required for a basic SQLite installation.

---

## Your First Energy Network

The core loop of FluxForge is: **craft components → build machines → connect with conduits → profit**.

### Step 1 — Craft Basic Components

Open a crafting table and start with the basics. You can view all recipes in-game with `/ff recipes`.

- **Copper Plate** — 4 copper ingots in a 2x2
- **Iron Plate** — 4 iron ingots in a 2x2
- **Basic Circuit** — copper plates + redstone + gold nuggets

These are the foundation for everything else. See the [Crafting Progression](Crafting-Progression) page for the full component tree.

### Step 2 — Craft a Generator

The generator is your first power source. You will need Machine Frames and a Basic Circuit to craft one. Once you have it, place it down.

### Step 3 — Add Fuel

Right-click the generator with **coal**, **charcoal**, or **coal blocks** to add fuel. The generator produces 10 FE per second and holds up to 1000 FE in its buffer.

| Fuel Type | Burn Time |
|-----------|-----------|
| Coal | 80 seconds |
| Charcoal | 40 seconds |
| Coal Block | 720 seconds |

### Step 4 — Connect Conduits

Conduits are **copper grate blocks**. Place them between your generator and any other machine to form an energy network. They connect automatically.

**Tip:** Hold **Shift** while right-clicking to place conduits next to each other without opening the machine menu.

### Step 5 — Connect a Machine

Place any machine and connect it to your generator via conduits. Energy will flow from the generator into the machine's buffer. Right-click any machine to see its current energy level in chat.

### Step 6 — Get the Flux Wrench

Craft a **Flux Wrench** from gold ingots and a stick. Right-clicking any machine with the wrench opens a GUI with full status information and controls.

---

## Next Steps

- Read the [Energy System](Energy-System) page to understand how energy flows
- Check [Machines](Machines) for a full breakdown of what each machine does
- See [Crafting Progression](Crafting-Progression) to plan your tech tree
