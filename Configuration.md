# Configuration

FluxForge's main configuration file is located at `plugins/FluxForge/config.yml`. Run `/ff reload` to apply changes without restarting the server.

---

## Full Default Configuration

```yaml
# FluxForge Configuration
language: en_us

database:
  type: sqlite # Change to 'mysql' for MySQL/MariaDB
  mysql:
    host: localhost
    port: 3306
    database: fluxforge
    username: root
    password: password
    pool-size: 10

machines:
  generator:
    production-per-tick: 10   # FE produced per second
    max-buffer: 1000          # Maximum FE the generator holds
    transfer-rate: 50         # FE pushed to network per tick
    coal-ticks: 80            # Burn ticks per coal item
  solar-panel:
    production-per-tick: 3
    max-buffer: 300
    transfer-rate: 20
  battery:
    max-buffer: 5000
    transfer-rate: 100
  electric-furnace:
    energy-cost: 50           # FE per smelt
  miner:
    energy-cost: 100          # FE per block mined
  mob-grinder:
    energy-cost: 75           # FE per mob killed
    radius: 8                 # Detection radius in blocks
  item-sorter:
    energy-cost: 10           # FE per sort operation
  charging-station:
    charge-rate: 10           # FE charged per second
```

---

## Option Reference

### language

The active translation file. Must match a filename in `plugins/FluxForge/translations/` without the `.yml` extension.

```yaml
language: en_us
```

### database.type

Set to `sqlite` (default) or `mysql`. See [Database Setup](Database-Setup) for MySQL configuration details.

### machines.generator.coal-ticks

How many ticks one piece of coal burns for. Charcoal burns for half this value, coal blocks burn for 9x this value. At the default of 80 ticks, one coal burns for 80 seconds.

### machines.mob-grinder.radius

The radius in blocks the mob grinder searches for hostile mobs. Increasing this significantly can impact performance on busy servers.

---

## Fuel Burn Times

Fuel burn times are derived from `coal-ticks`:

| Fuel | Ticks | Seconds |
|------|-------|---------|
| Coal | `coal-ticks` | 80s (default) |
| Charcoal | `coal-ticks / 2` | 40s (default) |
| Coal Block | `coal-ticks * 9` | 720s (default) |