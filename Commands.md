# Commands
---
Space is mostly GUI based, however, there are a few commands with their own respective permissions for both players and staff to use. 
### /Space
* Opens the primary Space GUI to list recipes, help, players currently online in space and enable the space texture pack easily.
* Usage: "/space"
* Permission: None
### /Space rules
* Lists the rules for space, definable in the config.yml. Supports colour codes.
* Usage: "/space rules"
* Permission: None
### /Astronauts
* Opens a GUI listing all of the players currently in space. Also accessible through the "/Space" GUI.
* Usage: "/astronauts" OR "/space astronauts"
* Permission: Space.View
### /Station
* On first use, creates a [space station](space-stations) for the cost defined in the prices.yml file. (By default $500000).
* On every other use, will teleport you to your space station completely free.
* Accessible through the use of a [rocket](Rockets)
* Usage: "/station"
* Permission: Space.Station.Create
### /Station reset (player)
* Deletes the space station of the specified player
* Usage: "/station reset (player)" (Without brackets)
* Permission: Space.Station.Reset
### /Station delete
* Deletes your space station (If you own one)
* Usage: "/station delete"
* Permission: Space.Station.Create AND Space.Station.Delete (As you'll need to be able to make a station in order to delete one)
### /Station tp
* Teleports you to another players space station without asking for their permission; recommended to only give to staff members.
* Usage: /Station tp (username)
* Permissions: Space.Station.Teleport
### /Space admin
* Opens the admin panel to space where you can view the cheat GUI, reload the config.yml, run the setup utility or edit the attributes of currently running Space planets without requiring a restart
* Usage: "/space admin"
* Permission: space.admin
### /Space backup
* Creates a dated copy of all of the .yml files included in space and puts them in a new .zip file under the /space/backups folder. Useful if making changes or worried about the influence of an update.
* Usage: "/space backup"
* Permission: space.admin
### /Space setup
* Creates the worlds loaded in space that are not currently created as regular worlds
* Low system resources may result in a crash due to a large number of files in worlds
* Before using this, it is highly recommended to read the [installation instructions](installation)
* Permission: As this may crash the server, it requires OP
### /Space cheat
* Opens up a cheat GUI to spawn space items in without crafting them (Admin only)
* Usage: "/space cheat"
* Permissions: space.admin or OP
### /Space give (player) (item)
* Gives the player specified the item provided (Admin only)
* Usage: "/space give (player) (item)"
* Permissions: space.admin or OP
### /Space rocket
* Opens up the [rocket](Rockets) GUI to switch planets without actually using a rocket
* Usage: "/space rocket"
* Permission: space.rocket
### /Space info (player)
* Opens up the info panel on a player, showing what upgrades they've currently got unlocked for their space suit, along with their currently worn armour (if any)
* Usage: "/space info (player)" (Without brackets)
* Permission: space.viewinfo