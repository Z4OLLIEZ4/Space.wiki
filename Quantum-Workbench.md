![Image unavailable](https://i.imgur.com/HyHozA5.png)

A Quantum Workbench is a workbench machine that can be used to edit a [Lightsaber](Lightsaber)'s attributes.

# Obtaining

## Crafting

Quantum Workbenches can be crafted using the following items:

* 1x Diamond
* 1x Glass Block
* 2x [Aluminium Rod](Aluminium-Rod)
* 2x [Aluminium Alloy Ingot](Aluminium-Alloy-Ingot)
* 2x [Palladium Ingot](Palladium-Ingot)

# Usage

## Editing Lightsabers

Pressing use on a Quantum Workbench will open its GUI. Lightsabers can be placed into the left slot, and can be converted to any Lightsaber that appears in the right side of the GUI. Clicking any of the Lightsabers will open a purchase confirmation, and confirming will subtract the cost of the Lightsaber from the player's balance.

![Image unavailable](https://i.imgur.com/PcnuCM1.png)

# Adding Lightsabers

To add Lightsabers, copy the default format that is stored within `config.yml`:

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

* One must define an active and inactive variant for any Lightsaber you create. This is so the blade can properly retract.
* The valid enchantments are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) and must be in the format shown above.
* One can currently define up to 15 Lightsabers.
* One can define up to 4 lines of lore.