OP players can use the **/job** command. It will allow them to query or change the jobs progression of any player. The command is available at permission level 2 or higher.

_/!\ This command is a new feature and is only available for 1.16.5 for the moment. If you play using another version, you can use the old commands /jobs-info, /jobs-set and /jobs-add that have a similar syntax and behavior._


***
## Statistics Command

    /jobs stats player [players]
    /jobs stats job [job]

The first command gives you a summary of the progression of a player (or multiple players) for all their jobs. The second command will show the progression of all active players for a given job. (sorted from most advanced to least advanced)
***
## Set Command

    /jobs set [players] [job] [level] [xp]

This command sets the progression of a player (or multiple players) in the given job to what ever progression you want. Do not set player jobs to negative values ! You can set the level and the xp to a precise number. The player will not receive any level rewards from the levels they may have unlocked.
***
## Add Command
   
    /jobs add [players] [job] [xp]

This commands will give xp to a player (or multiple players), and they will see the animation and gain any level rewards if the added xp makes them pass to a higher level.
