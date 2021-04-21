# Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/space` | Opens the Space Guide GUI. | None |
| `/space admin` | Opens the Space Admin Panel. | `space.admin` |
| `/space astronauts` | Opens a GUI for listing all players that are in a Space world. | `space.view` |
| `/space backup` | Backs up the configuration | `space.admin` |
| `/space cheat` | Opens the Space Cheat GUI. | `space.admin` |
| `/space give <player> <item>` | Gives a Space item to a player. | `space.admin` |
| `/space info <player>` | Displays a player's purchased [modules](Modular-Workbench) and any currently worn armor. | `space.viewinfo` |
| `/space rocket` | Opens the [Rocket](Rocket) GUI. | `space.rocket` |
| `/space rules` | Lists the rules for Space. | None |
| `/space setup` | Creates any worlds that are listed in the config and not yet created.<br>Low system resources may result in a crash due to a large number of files in worlds.<br>Before using this, it is highly recommended to read the [installation instructions](Installation). | `space.admin` |
| `/space station` | On first use, purchases a Space Station.<br>On every subsequent use, teleports a player to their Space Station. | `space.station.create` |
| `/station delete` | Deletes a player's own Space Station. | `space.station.create` and `space.station.delete` |
| `/station reset <player>` | Deletes the Space Station of a player. | `space.station.reset` |
| `/station tp <player>` | Teleports a player to another player's Space Station. | `space.station.teleport` |
| `/space summon <entity` | Summons a Space entity. | `space.summon` |

# Permissions

| Permission | Description |
| --- | --- |
| `space.admin` | Permits usage of `/space admin`, `/space backup`, `/space cheat`, `/space give`, `/space hooks`, `/space module`, `/space reload`, `/space setup`, and `/space advancement` (if [Crazy Advancements API](https://www.spigotmc.org/resources/crazy-advancements-api.51741/) is installed). |
| `space.charge` | Permits usage of `/space charge`. |
| `space.commandsigns` | Permits usage of [Command Signs](Command-Signs). |
| `space.rocket` | Permits usage of `/space rocket`. |
| `space.station.create` | Permits usage of `/space station`. |
| `space.summon` | Permits usage of `/space summon`. |
| `space.view` | Permits usage of `/space astronauts`. |
| `space.viewinfo` | Permits usage of `/space info`. |