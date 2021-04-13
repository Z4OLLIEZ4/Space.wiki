![Image unavailable](https://i.imgur.com/HyHozA5.png)

A Quantum Workbench is an easy-to-use machine that can edit a Lightsaber's attributes (Such as material, texture, durability, enchantments, damage and attack speed).

### Usage

* Place the Quantum Workbench.
* Right-click the Workbench while holding a [Lightsaber](Lightsaber).
* Select the Lightsaber variant you'd like to change your current Lightsaber to.
* Select "Purchase item" to complete the conversion.

![Image unavailable](https://i.imgur.com/PcnuCM1.png)

### Crafting

Quantum Workbenches can be crafted using the following items:

* 1x Diamond
* 1x Glass Block
* 2x [Aluminium Rod](Aluminium-Rod)
* 2x [Aluminium Alloy Ingot](Aluminium-Alloy-Ingot)
* 2x [Palladium Ingot](Palladium-Ingot)

### Adding Lightsabers (For server administrators)

To add your own Lightsabers, you'll need to copy the default format that is stored within `config.yml`. See below:

```yaml
Lightsabers:
  Default:
    cost: 10000 # The cost to buy the Lightsaber in the Quantum Workbench
    active: # The active variant of the Lightsaber we are making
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
    inactive: # The inactive variant of the Lightsaber we are making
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

* You must define an active and inactive variant for any Lightsaber you create. This is so the blade can properly retract.
* The valid enchantments are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) and must be in the format shown above.
* You can define up to 15 lightsabers currently.
* You can define up to 4 lines of lore.