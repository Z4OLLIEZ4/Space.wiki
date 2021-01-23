# Space API
Space contains an easy to use API which allows other developers to interact and create plugins which integrate with Space.
# Setup
Setting up the Space API is simple as it can be instantiated within one line:
```java
SpaceAPI api = new SpaceAPI();
```
# Methods and usage
## Main API
```java
api.getPlanets(); // Returns an ArrayList of the Planet objects Space is currently managing which contain multiple pieces of information about Space managed worlds, such as their display name, oxygen status, gravity status and more
```

```java
api.inSpacePlanet(Player player); // Returns a boolean value true/false based on whether or not the given player is in a planet managed by space
```

```java
api.inSpacePlanet(World world); // Returns a boolean value true/false based on whether or not the given world is a planet managed by space
```

```java
api.inSpacePlanetName(String worldName); // Returns a boolean value true/false based on whether or not the given world name (of type String) is managed by space
```

```java
api.getPlanet(Player player); // Gets the planet that a player is currently in. Will return null if they are not in a Space managed planet, otherwise will return the Planet object respective to the one they are in
```

```java
api.getPlanet(String world); // Gets the planet of a given world name. Will return null if the name of the world is not a Space managed planet, otherwise will return the Planet object respective to the string provided
```

```java
api.getPlanet(World world); // Gets the planet of a given world. Will return null if the world is not a Space managed planet, otherwise will return the Planet object respective to the world provided
```

```java
api.getPlanetByName(String name); // Gets the planet of a given world display name. Will return null if the world display name is not used on any Space managed planet
```

```java
api.getRecipe(String recipe); // Returns 9 ItemStacks corresponding to the crafting recipe name provided. These are case sensitive and the full list of applicable strings is the values within the Recipes.yml file.
```
* NOTE: If the case is not matched correctly, or the recipe is not present in the Recipes.yml file, it will throw a NullPointerException

```java
api.getStackFromString(String itemName); // Returns an ItemStack corresponding to the item name provided. This is case sensitive and the full list of applicable strings can be found within the Recipes.yml file. 
```
* NOTE: If the case is not matched correctly, or the recipe is not present in the Recipes.yml file, it will throw a NullPointerException

## Planet data type
The planet data type is fairly easy to use. It has the following methods
```java
planet.getWorld(); // Returns a String which is the name of the regular Minecraft world it corresponds with

planet.getDisplayName(); // Returns a String which is the display name of the regular Minecraft world it corresponds with

planet.hasAdvancedCreepers(); // Returns a boolean of whether or not creepers have enhanced explosions

planet.hasDeadAstronauts(); // Returns a boolean of whether or not the Planet will have the dead astronaut mob spawn

planet.hasOxygen(); // Returns a boolean of whether or not the world has oxygen

planet.hasGravity(); // Returns a boolean of whether or not the world has gravity

planet.timelock(); // Returns a boolean of whether or not the time is locked in the world

planet.timeSet(); // Returns an Integer of what the time is locked to in the world

planet.setHasOxygen(boolean hasOxygen); // Changes the oxygen state from true or false

planet.setHasGravity(boolean hasGravity); // Changes the gravity state from true or false

planet.setTimeLock(boolean timeLock); // Locks or unlocks the time

planet.setEnhancedCreepers(boolean enhancedCreepers); // Toggles if creepers have enhanced explosions in the world

planet.setDeadAstronauts(boolean deadAstronauts); // Toggles whether or not dead astronauts will spawn in the world
```
# Examples
## Example 1:
This example makes the planet with the corresponding World named "PlanetThree" have no oxygen, and every other world have gravity
```java
public void onEnable(){
  SpaceAPI api = new SpaceAPI();
  for(Planet planet : api.getPlanets()){
    if(planet.getWorld().equals("PlanetThree"){
      planet.setOxygen(false);
    } else {
      planet.setGravity(true);
    }
  }
}
```
## Example 2:
Creates a method that checks a Space crafting recipe for the presence of a specific material type (Such as Material.REDSTONE_BLOCK)
```java
SpaceAPI api = new SpaceAPI();
public boolean checkRecipe(String recipeName, Material material){
  ArrayList<ItemStack> items = api.getRecipe(recipeName);
  for(ItemStack item : items){
    if(item.getType().equals(material)){
      return true;
    }
  }
  return false;
}
```