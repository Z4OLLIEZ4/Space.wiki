| Command | Description | Permission |
| --- | --- | --- |
| `/space` | Opens the Space Guide GUI. | None |
| `/space rules` | Lists the rules for Space. | None |
| `/space astronauts` | Opens a GUI for listing all players that are in a Space world. | `space.view` |
| `/space station` | On first use, purchases a Space Station.<br>On every subsequent use, teleports a player to their Space Station. | `space.station.create` |
| `/station reset <player>` | Deletes the Space Station of a player. | `space.station.reset` |
| `/station delete` | Deletes a player's own Space Station. | `space.station.create` and `space.station.delete` |
| `/station tp <player>` | Teleports a player to another player's Space Station. | `space.station.teleport` |
| `/space admin` | Opens the Space Admin Panel. | `space.admin` |
| `/space backup` | Backs up the configuration | `space.admin` |
| `/space setup` | Creates any worlds that are listed in the config and not yet created.<br>Low system resources may result in a crash due to a large number of files in worlds.<br>Before using this, it is highly recommended to read the [installation instructions](Installation). | OP |
| `/space cheat` | Opens the Space Cheat GUI. | `space.admin` |
| `/space give <player> <item>` | Gives a Space item to a player. | `space.admin` |
| `/space rocket` | Opens the [Rocket](Rocket) GUI. | `space.rocket` |
| `/space info <player>` | Displays a player's purchased [modules](Modular-Workbench) and any currently worn armor. | `space.viewinfo` |