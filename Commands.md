# Commands
---
Space is mostly GUI-based. However, there are a few commands with their own respective permissions for both players and staff to use. 
### `/space`
* Opens the primary Space GUI to list recipes, open the wiki, and enable the Space resource pack easily.
* Permissions: None
### `/space rules`
* Lists the rules for Space, definable in `config.yml`. Supports colour codes.
* Permissions: None
### `/space astronauts`
* Opens a GUI listing all of the players currently in space. Also accessible through the `/space` GUI.
* Permissions: `space.view`
### `/space station`
* On first use, creates a [Space Station](Space-Stations) for the cost defined in `prices.yml` (By default, $500000).
* On every other use, will teleport you to your Space Station for free.
* Permissions: `space.station.create`
### `/station reset <player>`
* Deletes the Space Station of the specified player.
* Permissions: `space.station.reset`
### `/station delete`
* Deletes your Space Station (if you own one).
* Permissions: `space.station.create` and `space.station.delete` (as you'll need to be able to make a Space Station in order to delete one)
### `/station tp <player>`
* Teleports you to another player's Space Station without asking for their permission; recommended to only give to staff members.
* Permissions: `space.station.teleport`
### `/space admin`
* Opens the admin panel to Space where you can view the cheat GUI, reload `config.yml`, run the setup utility, or edit the attributes of currently running Space planets without requiring a restart.
* Permissions: `space.admin`
### `/space backup`
* Creates a dated copy of all of the `.yml` files included in Space and puts them in a new `.zip` file under the `plugins/Space/backups` folder. Useful if making changes or worried about the influence of an update.
* Permissions: `space.admin`
### `/space setup`
* Creates the worlds loaded in Space that are not currently created as regular worlds.
* Low system resources may result in a crash due to a large number of files in worlds.
* Before using this, it is highly recommended to read the [installation instructions](installation).
* Permissions: OP
### `/space cheat`
* Opens a cheat GUI to spawn Space items (Admin-only).
* Permissions: `space.admin` or OP
### `/space give <player> <item>`
* Gives a Space item to a player (Admin-only).
* Permissions: `space.admin` or OP
### `/space rocket`
* Opens the [Rocket](Rockets) GUI.
* Permissions: `space.rocket`
### `/space info <player>`
* Opens the info panel on a player, showing what upgrades they currently have for their Spacesuit, along with their currently worn armour (if any).
* Permissions: `space.viewinfo`