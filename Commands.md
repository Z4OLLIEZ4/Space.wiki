# Commands
### /Space
* Opens the Space GUI to list recipes, help, players currently online in space and enable the space texture pack easily.
* Usage: /Space
* Permission: None
### /Space rules
* Lists the rules for space, definable in the config.yml. Supports colour codes.
* Usage: /Space rules
* Permission: None
### /Astronauts
* Lists the people currently in space and orbit. Clicking the resulting message will teleport you to the player if you have the permissions to run "/tp (Player)" - This will automatically use your servers teleport system
* Usage: /Astronauts
* Permission: Space.View
### /Station
* On first use, creates a space station for the cost defined in the prices.yml file. (By default $500000).
* On every other use, will teleport you to your space station completely free.
* Usage: /Station
* Permission: Space.Station.Create
### /Stationtp
* Teleports you to another players space station without asking for their permission; recommended to only give to staff members.
* Usage: /Stationtp (username)
* Permissions: Space.Station.Teleport
### /Space admin
* Opens up an administrator GUI to spawn in items, create and manage attributes of space worlds, setup the plugin and reload the plugin configuration
* Due to the extreme power of this GUI, it requires OP to use.
### /Space setup
* Creates the worlds loaded in space that are not currently loaded
* Low system resources may result in a crash due to a large number of files in worlds
* For installation please see [installation](installation)
### /Space cheat
* Opens up a cheat GUI to spawn space items in without crafting them (Admin only)
* Permissions: space.admin or OP
### / Space admin
* Opens the admin panel to space where you can view the cheat GUI, reload the config.yml, run the setup utility or edit the attributes of currently running Space planets live
* Permissions: OP only as it has the potential to break space if used incorrectly 