# Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/space` | Opens the Space Guide GUI. | None |
| `/space admin` | Opens the Space Admin Panel. | `space.admin` |
| `/space advancement (grant\|revoke) <player> <advancement>` | Grants or revokes an advancement from a player.<br>Only available if [Crazy Advancements API](https://www.spigotmc.org/resources/crazy-advancements-api.51741/) is installed. | `space.admin` |
| `/space astronauts` | Opens a GUI for listing all players that are in a Space world. | `space.view` |
| `/space backup` | Backs up the configuration | `space.admin` |
| `/space charge [(all)]` | Fully charges the item in the player's hand, or all items in the player's inventory. | `space.charge` |
| `/space cheat` | Opens the Space Cheat GUI. | `space.admin` |
| `/space give <player> <item>` | Gives a Space item to a player. | `space.admin` |
| `/space guide` | Gives the Space Guide to the plaeyer. | None |
| `/space help` | Lists the commands for Space. | None |
| `/space hooks` | Lists the plugins that are currently hooked into Space. | `space.admin` |
| `/space info <player>` | Displays a player's purchased [modules](Modular-Workbench) and any currently worn armor. | `space.viewinfo` |
| `/space module (grant\|revoke) <player> <advancement>` | Grants or revokes a module from a player. | `space.admin` |
| `/space reload` | Reloads the configuration files for Space. | `space.admin` |
| `/space rocket` | Opens the [Rocket](Rocket) GUI. | `space.rocket` |
| `/space rules` | Lists the rules for Space. | None |
| `/space setup` | Creates any worlds that are listed in the config and not yet created.<br>Low system resources may result in a crash due to a large number of files in worlds.<br>Before using this, it is highly recommended to read the [installation instructions](Installation). | `space.admin` |
| `/space station` | On first use, purchases a Space Station.<br>On every subsequent use, teleports the player to their Space Station. | `space.station.create` |
| `/station delete` | Deletes the player's own Space Station. | `space.station.create` and `space.station.delete` |
| `/station reset <player>` | Deletes the Space Station of a player. | `space.station.reset` |
| `/station tp <player>` | Teleports a player to another player's Space Station. | `space.station.teleport` |
| `/space summon <entity>` | Summons a Space entity. | `space.summon` |
| `/space version` | Displays the current version of Space. | None |

# Permissions

| Permission | Description |
| --- | --- |
| `space.admin` | Permits usage of `/space admin`, `/space backup`, `/space cheat`, `/space give`, `/space hooks`, `/space module`, `/space reload`, `/space setup`, and `/space advancement` (if [Crazy Advancements API](https://www.spigotmc.org/resources/crazy-advancements-api.51741/) is installed). |
| `space.charge` | Permits usage of `/space charge [(all)]`. |
| `space.commandsigns` | Permits usage of [Command Signs](Command-Signs). |
| `space.regionbypass` | Bypasses region protection in [GriefPrevention](https://www.spigotmc.org/resources/griefprevention.1884/), [Lands](https://www.spigotmc.org/resources/lands-land-claim-plugin-grief-prevention-protection-gui-management-nations-wars-1-16-support.53313/), and [Towny](https://www.spigotmc.org/resources/towny-advanced.72694/). |
| `space.rocket` | Permits usage of `/space rocket`. |
| `space.station.create` | Permits usage of `/space station`. |
| `space.station.delete` | Permits usage of `/station delete`. |
| `space.station.reset` | Permits usage of `/station reset <player>`. |
| `space.station.tp` | Permits usage of `/station tp <player>`. |
| `space.summon` | Permits usage of `/space summon <entity>`. |
| `space.view` | Permits usage of `/space astronauts`. |
| `space.viewinfo` | Permits usage of `/space info <player>`. |