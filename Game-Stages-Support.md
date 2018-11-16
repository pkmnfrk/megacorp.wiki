The [Game Stages](https://minecraft.curseforge.com/projects/game-stages) mod can be used to guide player progression down specific paths, and lock items and recipes behind gates. MegaCorp has support for this mod both in terms of locking quests behind stages, and in terms of unlocking stages.

## Gating quests, rewards and Vending Machine items

In [quest definitions](Custom-Quests), [reward definitions](Custom-Rewards) and in the [Vending Machine](Vending-Machine), you can gate things behind stages. If the thing is not available, it will be completely hidden. In all cases, you will add a `game_stages` key to the definition. This key can be either a string, an array or a nested array. Each will be explained:

### String
```
"game_stages": "foo"
``` 
This means the thing will only be available if you have the `foo` stage.

### Array
```
"game_stages": ["foo", "bar"]
```
This means the thing will only be available if you have _all_ the listed stages, in this case `foo` and `bar`.

### Nested Array
```
"game_stages": [ [ "baz" ], ["foo", "bar"], "quux" ]
```
This means there are multiple conditions for having access. In this example, you need either `baz`, _OR_ you need both `foo` and `bar`, _OR_ you need `quux`. Single items may be specified as strings or arrays.

### Full example
Here's a quest that's locked behind the `basics` and `storage` stages:

```
{
  "id": "mycoolquest",
  ... other properties ...
  "game_stages": [ "basics", "storage" ]
}
```

This vending machine item is locked behind the `ae2` stage:

```
{
  "item": "minecraft:diamond_sword",
  ... other properties ...
  "game_stages": "ae2"
}
```

## Unlocking stages

Ok, ok, I lied above, there is no specific support for unlocking anything. However, there is support for running commands in certain cases. Specifically, you can run commands when a specific quest is completed.

If you are creating a custom quest, add this to its definition. If you wish to modify a built-in quest, find out the ID of the quest (try `/megacorp dumpQuests` to get a list), and make a custom quest with just the ID, and this:

```
{
  "id": "somequest",
  ... other properties ...
  "command": "/gamestage add $player somestage"
}
```

As described on [Custom Quests](Custom-Quests), the `$player` variable will resolve to the username of the player whose corporation completed the quest. Note that this is the _owner_ of the corporation, not the player who actually submitted the items (if they are different).