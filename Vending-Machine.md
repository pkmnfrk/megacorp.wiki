Note: This feature is primarily intended for server owners or mod pack creators. It's less useful if you're playing Single Player!

If you want to sell items to your players, the Vending Machine block is the easiest way to do this. The Vending Machine can be configured to sell items in exchange for Money or Dense Money. The liquid that is consumed to purchase the item is voided, so this can't be used for player-to-player purchases, only server-to-player!

## Configuration

### Enabling the block

In order to use the Vending Machine, you must enable it in the main configuration, located at `config/megacorp/megacorp.cfg`. There are two relevant settings:

`B:vendingMachineEnabled` - If this is set to false, the Vending Machine is not disabled. If true, then it's enabled and available for use.

`B:vendingMachineRecipeEnabled` - If this is set to false, then the Vending Machine will not have a recipe. If true, then it will. In all cases, it will be available via JEI or creative mode.

### Configuring the items

In order to set the items available, you will need to edit `config/megacorp/vending.json`. This JSON file contains an object with a single key, `items`. This key has an array that contains all the items. The base structure looks like this:

```
{
  "items": [
     ... items here ...
  ]
}
```

Each item is another JSON object that looks like this:

```
{
  "item": "minecraft:diamond_sword",
  "cost": "100",
  "cost_type": "money",
  "nbt": {
    "ench": [
      {
        "id": 16,
        "lvl": 10
      }
    ]
  },
  "game_stages": "test"
}
```

Here's what each key means:

| Key | Description |
| --- | --- |
| item | A reference to the item you want to sell. It generally goes `modname:itemname:meta`. Use `Alt-F3+H` in game and mouse over items to see their names.  |
| cost | The price of the item, measured in `mB`. |
| cost_type | The currency to use. This can be `money` or `dense_money`. |
| nbt | If the item should have some NBT data attached, use this. What you can put here is beyond the scope of this document, but if you search `minecraft item nbt` in your favourite search engine, you should be able to find something. Also, this should be in JSON object form, not in the condensed form you would use in game. |
| game_stages | If you use the [Game Stages](https://minecraft.curseforge.com/projects/game-stages) mod, you can lock an item behind stages. See [Game Stages Support](Game-Stages-Support.md) for more information. |

