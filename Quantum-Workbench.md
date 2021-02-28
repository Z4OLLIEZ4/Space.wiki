# Quantum Workbench
![Image unavailable](https://i.imgur.com/HyHozA5.png)

The quantum workbench is an easy to use machine that can edit a lightsabers attributes (Such as material, texture, durability, enchantments, damage and attack speed)

### Usage
* Place the quantum workbench
* Right-click the workbench while holding a [lightsaber](Lightsaber)
* Select the lightsaber variant you'd like to change your current lightsaber to
* Select "Purchase item" to complete the conversion

![Image unavailable](https://i.imgur.com/PcnuCM1.png)

### Crafting
To craft a quantum workbench, you'll need the following resources:
* 1x diamond
* 1x glass block
* 2x [aluminium rod](aluminium-rod)
* 2x [aluminium alloy ingot](aluminium-alloy-ingot)
* 2x [palladium ingot](palladium-ingot)

### Adding your own lightsabers (For server administrators)
To add your own lightsabers, you'll need to copy the default format that is stored within the config.yml. See below:
```yaml
Lightsabers:
  Default:
    cost: 10000 # The cost to buy the lightsaber in the quantum workbench
    active: # The active variant of the lightsaber we are making
      name: '&cLightsaber'
      type: STONE_SWORD
      modeldata: 1234568
      activate-sound: lightsaber_on
      enchanted: true
      damage: 20
      attackspeed: 2
      lore:
        1: '&7A powerful plasma blade'
        2: '&7Right click to toggle states'
        3: '&aActive'
      enchantments:
      - 'FIRE_ASPECT:2'
    inactive: # The inactive variant of the lightsaber we are making
      name: '&cLightsaber'
      type: STONE_SWORD
      modeldata: 1234567
      deactivate-sound: lightsaber_off
      enchanted: false
      damage: 0
      attackspeed: 0
      lore:
        1: '&7A powerful plasma blade'
        2: '&7Right click to toggle states'
        3: '&cInactive'
```

A few notes:
* You must define an active and inactive variant for any lightsaber you create. This is so the blade can properly retract.
* The valid enchantments are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) and must be in the format shown above
* You can define up to 15 lightsabers currently
* You can define up to 4 lines of lore