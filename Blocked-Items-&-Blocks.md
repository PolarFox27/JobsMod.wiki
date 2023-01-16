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
Don't forget to check your file syntax here: [JSON Validator](https://jsonlint.com/)