# Example Vanilla Trade

```json
"villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD",
        "lore": [
          "&7Mythical wood",
          "&aWhere did i come from?"
        ],
        "enchantments": {
          "SHARPNESS": 9000
        }
      },
      "cost_two": {
        "material": "GOLD_NUGGET",
        "name": "&e&lGold Nuggie"
      },
      "result": {
        "material": "DIAMOND_SWORD",
        "name": "&a&lSword of the configuratator",
        "enchantments": {
          "UNBREAKING": 5
        }
      },
      "max_trade_uses": -1,
      "give_result_item": true,
      "commands_to_execute": [
        "say %player% Thank you dude!"
      ]
    }
  ]
```

The fields for this object are explained [here](https://github.com/Burchard36/VillagerTraders/wiki/Creating-a-villager-trade!#creating-a-vanilla-villager-trade)

# Example MMO Items Trade

```json
"villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD",
        "lore": [
          "&7Mythical wood",
          "&aWhere did i come from?"
        ],
        "enchantments": {
          "SHARPNESS": 9000
        }
      },
      "cost_two": {
        "material": "GOLD_NUGGET",
        "name": "&e&lGold Nuggie"
      },
      "result": {
        "mmo_item_id": "STARTER_SWORD",
        "mmo_item_type": "SWORD"
      },
      "max_trade_uses": -1,
      "give_result_item": true,
      "commands_to_execute": [
        "say %player% Thank you dude!"
      ]
    }
  ]
```

The fields for this object are explained [here](https://github.com/Burchard36/VillagerTraders/wiki/Creating-a-villager-trade!#creating-a-mmo-items-trade)

# Example Custom Items Trade

```json
"villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD",
        "lore": [
          "&7Mythical wood",
          "&aWhere did i come from?"
        ],
        "enchantments": {
          "SHARPNESS": 9000
        }
      },
      "cost_two": {
        "material": "GOLD_NUGGET",
        "name": "&e&lGold Nuggie"
      },
      "result": {
        "custom_items_id": "YourItemID"
      },
      "max_trade_uses": -1,
      "give_result_item": true,
      "commands_to_execute": [
        "say %player% Thank you dude!"
      ]
    }
  ]
```
The fields for this object are explained [here](https://github.com/Burchard36/VillagerTraders/wiki/Creating-a-villager-trade!#creating-a-mmo-items-trade)

# Creating a Vanilla Villager Trade

## `cost_one` `cost_two` and `cost_result`

cost_one is ALWAYS required! This is the first item when you open the Trade and select it

cost_two may be removed entirely, this is the second item when you open the Trade and select it

cost_result is ALWAYS required! This is the reward that the player will receive when they finish the trade!

## `material`

This is the material that you want the item to be, must match one of [these](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

***Not required if you are using a MMO Items or Custom items***

## `name`

This is the display name you want the item to have, support color codes using the **&** symbol

*** Not required ***

## `lore`

This is the Lore that you want the item to have, each new line you make represents a new line on the item
support color codes using the **&** symbol

## `enchantments`

This is a Map of enchantments you want the item to have, the enchantments are named what you would find them named in game, with spaced replaced by underscores (_). There is no level limit to these enchantments, nor limit to how many you put on.

*** This field is not required***


**Please note! You can use all of these fields on both ingredients to trades as well as the result!**

# Creating a MMO Items Trade

## `mmo_item_type`

This is the type of item the MMO Items you want go be displayed will be, this is the same as how you use it in the plugin, eg SWORD, ARMOR etcetc

If this value is set, it will override all vanilla set configurations

*** This field is required ***

## `mmo_item_id`

This the actual ID of the item you want displayed

*** This field is required ***

# Creating a Custom Items Trade

## `custom_items_id`

This is the ID of the custom item you want displayed

*** This field is required ***

# The result Items