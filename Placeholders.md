Space hooks into [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) automagically and registers three placeholders for use by other plugins. 

## Placeholders
### %space_oxygen%
Displays the current amount of oxygen of any in-use oxygen tank. Will return "Infinite" in an oxygenated world.
### %space_oxygen_max%
Displays the maximum oxygen storage the in-use oxygen tank has. Will return "Infinite" in an oxygenated world.
### %space_planet%
Displays the display name of the space planet you are currently in. Will return null for any non-space planet.