# Commands
---
Space is mostly GUI based. However, there are a few commands with their own respective permissions for both players and staff to use. 
### `/space`
* Opens the primary Space GUI to list recipes, open the wiki, and enable the space resource pack easily.
* Usage: `/space`
* Permission: None
### `/space rules`
* Lists the rules for space, definable in the config.yml. Supports colour codes.
* Usage: `/space rules`
* Permission: None
### `/space astronauts`
* Opens a GUI listing all of the players currently in space. Also accessible through the `/space` GUI.
* Usage: `/space astronauts`
* Permission: Space.View
### `/space station`
* On first use, creates a [Space Station](space-stations) for the cost defined in the prices.yml file. (By default, $500000).
* On every other use, will teleport you to your Space Station completely free.
* Accessible through the use of a [Rocket](Rockets)
* Usage: `/space station`
* Permission: Space.Station.Create
### `/station reset <player>`
* Deletes the Space Station of the specified player
* Usage: `/station reset <player>`
* Permission: Space.Station.Reset
### `/station delete`
* Deletes your Space Station (If you own one)
* Usage: `/station delete`
* Permission: Space.Station.Create AND Space.Station.Delete (As you'll need to be able to make a Space Station in order to delete one)
### `/station tp <player>`
* Teleports you to another player's Space Station without asking for their permission; recommended to only give to staff members.
* Usage: `/station tp <player>`
* Permissions: Space.Station.Teleport
### /space admin
* Opens the admin panel to Space where you can view the cheat GUI, reload the config.yml, run the setup utility, or edit the attributes of currently running Space planets without requiring a restart.
* Usage: `/space admin`
* Permission: space.admin
### `/space backup`
* Creates a dated copy of all of the .yml files included in Space and puts them in a new .zip file under the `plugins/Space/backups` folder. Useful if making changes or worried about the influence of an update.
* Usage: `/space backup`
* Permission: space.admin
### `/space setup`
* Creates the worlds loaded in Space that are not currently created as regular worlds.
* Low system resources may result in a crash due to a large number of files in worlds.
* Before using this, it is highly recommended to read the [installation instructions](installation).
* Permission: As this may crash the server, it requires OP.
### `/space cheat`
* Opens a cheat GUI to spawn Space items in without crafting them (Admin only).
* Usage: `/space cheat`
* Permissions: space.admin or OP
### `/space give <player> <item>`
* Gives the player specified the item provided (Admin only).
* Usage: `/space give <player> <item>`
* Permissions: space.admin or OP
### `/space rocket`
* Opens the [Rocket](Rockets) GUI to switch planets without actually using a Rocket.
* Usage: `/space rocket`
* Permission: space.rocket
### `/space info <player>`
* Opens the info panel on a player, showing what upgrades they currently have for their Spacesuit, along with their currently worn armour (if any).
* Usage: `/space info <player>`
* Permission: space.viewinfo