# Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/space` | Opens the Space Guide GUI. | None |
| `/space admin` | Opens the Space Admin GUI. | `space.admin` |
| `/space advancement (grant\|revoke) <player> <advancement>` | Grants or revokes an advancement to or from a player.<br>Only available if [Crazy Advancements API](https://www.spigotmc.org/resources/crazy-advancements-api.51741/) is installed. | `space.advancement` |
| `/space astronauts` | Opens a GUI for listing all players that are in a Space world. | `space.view` |
| `/space backup` | Backs up the Space configuration files. | `space.backup` |
| `/space charge [(all)]` | Fully charges the item in the player's hand, or all items in the player's inventory. | `space.charge` |
| `/space cheat` | Opens the Space Cheat GUI. | `space.cheat` |
| `/space give <player> <item> (<count>)` | Gives a Space item to a player. | `space.give` |
| `/space guide` | Gives the Space Guide to the player. | `space.guide` |
| `/space help [<page>]` | Lists the commands for Space. | `space.help` |
| `/space hooks` | Lists the plugins that are currently hooked into Space, and their versions. | `space.hooks` |
| `/space info [<player>]` | Displays a player's purchased [modules](Modular-Workbench) and any currently worn armor. | `space.viewinfo` |
| `/space module (grant\|revoke) <player> <module>` | Grants or revokes a module to or from a player. | `space.module` |
| `/space reload` | Reloads the Space configuration files. | `space.reload` |
| `/space rocket` | Opens the [Rocket](Rocket) GUI. | `space.rocket` |
| `/space rules` | Lists the rules for Space. | `space.rules` |
| `/space setup` | Creates any worlds that are listed in the config and not yet created.<br>Low system resources may result in a crash due to a large number of files in worlds.<br>Before using this, it is highly recommended to read the [installation instructions](Installation). | `space.setup` |
| `/space station` | On first use, purchases a Space Station.<br>On every subsequent use, teleports the player to their Space Station. | `space.station.create` |
| `/station delete` | Deletes the player's own Space Station. | `space.station.create` and `space.station.delete` |
| `/station reset <player>` | Deletes the Space Station of another player. | `space.station.reset` |
| `/station tp <player>` | Teleports the player to another player's Space Station. | `space.station.teleport` |
| `/space summon <entity> [(-baby)]` | Summons a Space entity. | `space.summon` |
| `/space version` | Displays the current version of Space. | `space.version` |

# Permissions

| Permission | Description |
| --- | --- |
| `space.admin` | **(DEPRECATED; Use `space.*` instead)** Permits everything, including `/space admin`. |
| `space.advancement` | Permits usage of `/space advancement (grant\|revoke) <player> <module>` (if [Crazy Advancements API](https://www.spigotmc.org/resources/crazy-advancements-api.51741/) is installed). |
| `space.backup` | Permits usage of `/space backup`. |
| `space.charge` | Permits usage of `/space charge [(all)]`. |
| `space.commandsigns.create` | Permits creation of [Command Signs](Command-Signs). |
| `space.commandsigns.use` | Permits usage of Command Signs. |
| `space.debug` | Permits usage of [Debug Wands](Debug-Wand). |
| `space.give` | Permits usage of `/space give <player> <item> (<count>)`. |
| `space.guide` | Permits usage of `/space guide`. |
| `space.help` | Permits usage of `/space help <page>`. |
| `space.hooks` | Permits usage of `/space hooks`. |
| `space.module` | Permits usage of `/space module (grant\|revoke) <player> <module>`. |
| `space.regionbypass` | Bypasses region protection in [GriefPrevention](https://www.spigotmc.org/resources/griefprevention.1884/), [Lands](https://www.spigotmc.org/resources/lands-land-claim-plugin-grief-prevention-protection-gui-management-nations-wars-1-16-support.53313/), and [Towny](https://www.spigotmc.org/resources/towny-advanced.72694/). |
| `space.reload` | Permits usage of `/space reload`. |
| `space.rocket` | Permits usage of `/space rocket`. |
| `space.rules` | Permits usage of `/space rules`. |
| `space.setup` | Permits usage of `/space setup`. |
| `space.station.create` | Permits usage of `/space station`. |
| `space.station.delete` | Permits usage of `/station delete`. |
| `space.station.reset` | Permits usage of `/station reset <player>`. |
| `space.station.teleport` | Permits usage of `/station tp <player>`. |
| `space.summon` | Permits usage of `/space summon <entity> [(-baby)]`. |
| `space.update` | Enables a notification for whether the plugin is outdated, displayed upon joining. |
| `space.version` | Permits usage of `/space version`. |
| `space.view` | Permits usage of `/space astronauts`. |
| `space.viewinfo` | Permits usage of `/space info <player>`. |