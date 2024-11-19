There are multiple ways to block items and blocks and specify at which level they are unlocked in the mod:

| Config File      | Usage      |
|----------------|----------------|
| blocked_blocks.json   | Configure certain blocks to be unbreakable before the required level is reached.   |
| blocked_block_usages.json   | Prevents a player from interacting with certain blocks before a certain level is reached.   |
| blocked_crafts.json   | Configure certain items/blocks to be uncraftable before the required level is reached.   |
| blocked_equipments.json   | Configure certain items to be unequippable (as armor) before the required level is reached.   |
| blocked_left_clicks.json  | Prevents a player from using the left click with certain items (tools, weapons, etc)   |
| blocked_right_clicks.json   | Prevents a player from using the right click with certain items (food, ender pearls, etc)   |
| blocked_placements.json   | Prevents a player from placing certain blocks before a certain level is reached.   |


1. Blocked Crafts -> certain items/blocks are uncraftable before the required level is reached.
2. Blocked Blocks -> certain blocks are unbreakable before the required level is reached.
3. Blocked Equipments -> the player can't put armor pieces before the required level is reached.
4. Blocked Left Clicks -> prevents a player from using the left click with an item (useful to block tools and swords for example)
5. Blocked Right Clicks -> prevents a player from using the right click with an item (food, ender pearl, etc)
6. Blocked Placements -> prevents a player from placing certain blocks before a certain level is reached.
7. Blocked Block Use -> prevents a player from interacting with certain blocks before a certain level is reached.

You can configure any job to gain xp using any of those 6 categories. Each category has its own config file, all stored in the _**blocked**_ folder.
***

## Blocked Crafts
You can configure crafts to be blocked until the player reaches a particular level for a certain job. The player will only be able to craft those items/blocks once he reaches that particular level in the job. This is configured in the **_blocked_crafts.json_** file. The file has the following structure:

     {
        "miner":[
            {"item":"minecraft:iron_boots","level":2},
            {"item":"minecraft:book","level":5},
            {"item":"minecraft:diamond_chestplate","level":10}
        ],
        "hunter":[
            {"item":"minecraft:diamond_pickaxe","level":3},
            {"item":"minecraft:enchanting_table","level":18},
            {"item":"minecraft:ender_eye","level":18}
        ]
    }

With this example configuration, the player wont be able to craft books until he reaches Miner level 5, he wont be able to craft ender eyes until he reaches Hunter level 18, etc. You can add as many items/blocks as you want (but not duplicates !) for any jobs at any level. The levels can be anything from 1 to the max level of the job (configured in the **levels.json** file). Not every job needs an entry in this file.
***
## Blocked Blocks Breaking
You can configure blocks to be impossible to break until the player reaches a particular level for a certain job. The player will only be able to break those blocks once he reaches that particular level in the job. This is configured in the **_blocked_blocks.json_** file. The file has the following structure:

     {
        "miner":[
            {"block":"minecraft:iron_ore","level":2},
            {"block":"minecraft:andesite","level":5}
        ],
        "hunter":[
            {"block":"minecraft:obsidian","level":18}
        ]
    }

With this example configuration, the player wont be able to break iron ores until he reaches Miner level 2, he wont be able to break obsidian until he reaches Hunter level 18, etc. You can add as many blocks as you want (but not duplicates !) for any jobs at any level. The levels can be anything from 1 to the max level of the job (configured in the **levels.json** file). Not every job needs an entry in this file.

***

## Blocked Equipments / Right Clicks / Left Clicks
These files are configured in the same way as the Blocked Crafts file. You can look at the template for inspiration.

***

## Blocked Block Use / Block Placement
These files are configured in the same way as the Blocked Blocks file. You can look at the template for inspiration.

_Note: only available from version 3.3.0.0 onwards. (currently released only for 1.18.2)_


*** 

### Don't forget to check your file syntax here: [JSON Validator](https://jsonlint.com/)