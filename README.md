# NullFarmer

Custom farming plugin for Bukkit/Spigot/Paper.

## Features

- Custom farmer items
- Configurable item names and lore
- HEX (`&#FFFFFF`) and `&` color support
- Configurable radius and cooldowns
- Farming automation mechanics

## Items

### Gardener Orb
Grow nearby crops instantly.
### Watering Can
Hydrate farmland in an area.
### Harvester Sickle
Harvest and replant crops automatically.

## Installation

1. Put `NullFarmer.jar` into `/plugins`
2. Start the server
3. Configure files in `plugins/NullFarmer/`

## Commands

```text
/nullfarmer give <player> <item> [amount]
/nullfarmer reload
```

Examples:

```text
/nullfarmer give Zloba_ orb
/nullfarmer give Zloba_ watercan 3
/nullfarmer give Zloba_ sickle
```

## Permissions

```text
nullfarmer.admin
nullfarmer.give
nullfarmer.reload
```

## Configuration

Supports:

```yaml
HEX colors:
"&#7CFF7CText"

Legacy colors:
"&aText"
```

All item settings can be changed in:

```text
plugins/NullFarmer/config.yml
```

## License

MIT
