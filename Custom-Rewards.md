If you wish to create custom rewards, read forth and learn. It's slightly more straight forward than creating [Custom Quests](Custom-Quests), but can be a bit tricky.

You will need to create at least two files in this folder: a JSON file that has the quest data, and a text file with translation strings. More on the latter one later.

Your JSON file should look like this. Call it `myrewards.json` or whatever you want (just make sure it ends in .json!)

```
[

]
```

You're going to put your specific rewards in the middle there, between the `[` and `]`. Make sure each reward is separated by a comma!

An individual reward looks like this:

```
{
    "class": "com.mike_caron.megacorp.reward.CommandReward$Factory",
    "id": "diamonds",
    "ranks": 5,
    "firstCost": 1000,
    "costScale": "mult",
    "costScaleFactor": 2,
    "onlyOwner": true,
    "commands": [
      [
        "/give $player minecraft:diamond 1",
        "/give $player minecraft:emerald 1"
      ],
      "/give $player minecraft:diamond 2",
      "/give $player minecraft:diamond 4",
      "/give $player minecraft:diamond 8",
      "/give $player minecraft:diamond 16"
    ],
    "game_stages": "foo"
  }
```

This is a lot, but again, some careful reading will prove useful. Here's what each line means:

| Key | Meaning |
| --- | ------- |
| class | This line specifies what kind of reward it is. You have to pick from a set list, which is listed below. |
| id | This is a unique code that you assign to your reward. It shouldn't match any other reward, unless you're overriding some properties. Hint: try taking the title of your reward (eg, "Free Diamonds") and removing all the spaces and making it lower case (eg, `freediamonds`) |
| ranks | This is how many levels of reward you can purchase. If you specify 5, then you can buy it 5 times. Generally the cost will go up with each rank (but, it doesn't have to). |
| firstCost | This is the cost of the first rank, as implied. Generally, this value will be modified in some way to determine the costs of the other ranks. |
| costScale | This determines _how_ we modify the `firstCost` value for each rank. It can be either `mult` or `add`. If it's `mult`, then we multiply the cost by `costScaleFactor` for each rank. If it's `add`, then add `costScaleFactor` for each rank. |
| costScaleFactor | See `costScale` |
| onlyOwner | If the commands you need to run require the affected player to be online, then set this to `true`, so that only the owner of the corporation can purchase it. If this is false, then any player can purchase it (though it will still affect only the owner) |
| commands | An array of commands to run at each rank. Each command can be a string, or an array of strings (if you want to run multiple commands). In each case, the command(s) will be executed as soon as the reward is purchased. In each string, you may specify `$player` to insert the username of the owner of the corporation. |
| game_stages | If you wish to use the [Game Stages](https://minecraft.curseforge.com/projects/game-stages) mod, you can filter the reward to make it unavailable until the player has a specific stage. See [Game Stages Support](Game-Stages-Support) for more information. |

### Available classes
The available classes for use in the `class` property are:

| Class | Description |
| --- | --- |
| com.mike_caron.megacorp.reward.CommandReward$Factory | Executes commands on rank up. Adds the `command` property. |

In the future, more classes may be added. (There are more built in, but they're not useful for custom rewards)

### Sidebar: The math of `costScale`

Assume your `firstCost` is set to 500, and `costScaleFactor` is set to 2. Here's what each `costScale` value means:

|Level|`add`|`mult`|
|---|---|---|
| 1 | 500 | 500 |
| 2 | 502 | 1000 |
| 3 | 504 | 2000 |
| 4 | 506 | 4000 |
| 5 | 508 | 8000 |

If, instead, you set `costScaleFactor` to 100, it would look like this:

|Level|`add`|`mult`|
|---|---|---|
| 1 | 500 | 500 |
| 2 | 600 | 50000 |
| 3 | 700 | 5000000 |
| 4 | 800 | 500000000 |
| 5 | 900 | 2147483647 |

In that last case, the number would get so big that it overflowed and was capped. Regardless, if you use `add`, then you wan to use big numbers. If you use `mult`, you want to use small numbers.

### End Sidebar
Now that you have your reward, it's time to plop it in to the JSON file we saw above.

```
[
  {
    "class": "com.mike_caron.megacorp.reward.CommandReward$Factory",
    "id": "diamonds",
    "ranks": 5,
    "firstCost": 1000,
    "costScale": "mult",
    "costScaleFactor": 2,
    "onlyOwner": true,
    "commands": [
      [
        "/give $player minecraft:diamond 1",
        "/give $player minecraft:emerald 1"
      ],
      "/give $player minecraft:diamond 2",
      "/give $player minecraft:diamond 4",
      "/give $player minecraft:diamond 8",
      "/give $player minecraft:diamond 16"
    ],
    "game_stages": "foo"
  }
]
```

Ok, now you need to make the language file. Assuming you use English primarily, call this file en_us.lang. If you want to translate it into another language, name it similarly (eg, fr_ca.lang for Canadian French). This one is a lot easier, and should look like this:

```
diamonds.title=Free Diamonds
diamonds.desc=Get free diamonds for ranking up
```

Basically, just put the id of the quest you made above on both lines, and put the actual text in you want. Every reward you make should go into the same language file on separate lines, even if you split your rewards into multiple files.

For bigger examples, check inside the MegaCorp .jar file (it's actually a ZIP file, so you can open it with 7-Zip or your favourite program), and look in the [assets/megacorp/rewards folder](https://github.com/pkmnfrk/megacorp/src/main/resources/assets/megacorp/rewards).

One other thing: You can also use this to override existing rewards if you want to tweak the properties. The biggest use of this might be to lock rewards behind GameStages. In this case, you only need to specify the properties you want to change:

```
{
  "id": "lower_quest_requirements",
  "game_stages": "foo"
}
```

However, note that you cannot change the type of a reward this way. So, unfortunately it's not possible to attach commands to built-in quests.

If you're having trouble, come swing by the Discord, where we can help you out!

https://discord.gg/JvjaWtu
