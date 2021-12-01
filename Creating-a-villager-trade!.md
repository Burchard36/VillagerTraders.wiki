# Example Vanilla Trade

```json
  "villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD"
      },
      "cost_two": {
        "material": "GOLD_NUGGET"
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

The fields for this object are explained [here]()

# Example MMO Items Trade

```json
  "villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD"
      },
      "cost_two": {
        "material": "GOLD_NUGGET"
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

The fields for this object are explained [here]()

# Example Custom Items Trade

```json
  "villager_trade_options": [
  {
      "cost_one": {
        "material": "SPRUCE_WOOD"
      },
      "cost_two": {
        "material": "GOLD_NUGGET"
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
The fields for this object are explained [here]()

# Creating a Vanilla Villager Trade

# Creating a MMO Items Trade

# Creating a Custom Items Trade

# The result Items