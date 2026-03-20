# Commands and Permissions

---

## Commands

All commands can be run as `/fluxforge` or the shorter `/ff` alias.

### Player Commands

| Command | Description |
|---------|-------------|
| `/ff recipes` | Opens the in-game recipe browser |

### Admin Commands

All admin commands require the `fluxforge.admin` permission (default: op).

| Command | Description |
|---------|-------------|
| `/ff give <machine> [amount]` | Gives a machine item |
| `/ff givecomponent <component> [amount]` | Gives a component item |
| `/ff givewrench` | Gives a Flux Wrench |
| `/ff setenergy <amount>` | Sets energy on the machine you are looking at |
| `/ff language <lang>` | Switches the active language |
| `/ff language` | Shows the current active language |
| `/ff reload` | Reloads config and translation files |
| `/ff migratedb confirm` | Migrates SQLite data to MySQL |

---

## Machine Names

For use with `/ff give`:

`generator`, `solar_panel`, `battery`, `electric_furnace`, `miner`, `mob_grinder`, `item_sorter`, `conduit`, `charging_station`

## Component Names

For use with `/ff givecomponent`:

`copper_plate`, `iron_plate`, `gold_plate`, `basic_circuit`, `advanced_circuit`, `machine_frame`, `energy_core`, `flux_coil`, `flux_crystal`, `advanced_machine_frame`, `energy_cell`, `jetpack`

---

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `fluxforge.admin` | Access to all admin commands | op |

The `/ff recipes` command requires no permission and is available to all players.