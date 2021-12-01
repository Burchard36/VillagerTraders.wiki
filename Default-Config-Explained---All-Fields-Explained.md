As of now, the default configuration is this here:

```json
{
  "traders": [
    {
      "citizens_npc_id": 0,
      "villager_type": "MASON",
      "villager_trade_options": [
        {
          "cost_one": {
            "material": "SPRUCE_WOOD",
            "custom_items_id": "TradeTest",
            "enchantments": {}
          },
          "cost_two": {
            "material": "SPRUCE_WOOD",
            "custom_items_id": "TradeTest",
            "enchantments": {}
          },
          "result": {
            "material": "GOLD_NUGGET",
            "mmo_item_id": "STARTER_SWORD",
            "mmo_item_type": "SWORD",
            "enchantments": {}
          },
          "max_trade_uses": -1,
          "give_result_item": true,
          "commands_to_execute": [
            "say %player% hello"
          ]
        },
        {
          "cost_one": {
            "material": "GOLD_NUGGET",
            "mmo_item_id": "STARTER_SWORD",
            "mmo_item_type": "SWORD",
            "enchantments": {}
          },
          "cost_two": {
            "material": "SPRUCE_WOOD",
            "custom_items_id": "TradeTest",
            "enchantments": {}
          },
          "result": {
            "material": "GOLD_INGOT",
            "enchantments": {}
          },
          "max_trade_uses": -1,
          "give_result_item": false
        }
      ]
    }
  ]
}
```

Please note, this may be slightly different from time to time, i will try me best to update this as time goes on!

# `traders`

This is a JsonArray that represents Citizens2 Villager configuration's, this is basically the main root of the configuration :)

***This is a required field***

# `citizens_npc_id`

This begins a single NPC configurations, you must create a new JsonObject inside of the `traders` array.

From there, this field represent the ID of the Citizens2 NPC you want to be effected by this plugin. This plugin will effect this NPC temporarily for these reasons:

* Changing the Entity's type to Villager
* Changing Villager Type
* Adding a meta-data tag to the Citizens2 NPC called `block-trades` and sets its value to `false` this basically allows trades to be enabled between Citizens2 VillagerNPC's

***This is a required field***

# `villager_type`

This simply allows you to set the Profession of the NPC, this has no effect on the trades and is only cosmetic, view a list of available values for
this field [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Profession.html)

***This is a required field***

# `villager_trade_options`

This is the JsonArray the stores the actual trade configurations, please view [here](https://github.com/Burchard36/VillagerTraders/wiki/Creating-a-villager-trade!) to see how to create trades!