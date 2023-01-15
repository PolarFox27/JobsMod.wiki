## The Level Files
Each job is made of levels, and the player needs a certain amount of xp to pass to the next level. Levels are important as it is when reaching a new level that the player gets rewards and unlock items and blocks. The configuration of those levels is made in the file **_levels.json_**.
This file has the following structure :

    {
        "miner" : [100, 200, 300, 400, 500],
        "hunter" : [50, 200, 302, 4000, 500, 600, 10000]
    }

In this configuration, there are 2 jobs : **miner** and **hunter**. The numbers following the names are the xp needed to pass each level. Example, to go from level 0 to level 1 for the job miner, you need 100xp. To go from level 1 to 2, you need 200xp, etc. You can also see that each job may have a different number of level and different xp needed for each level.
You add many jobs as you want, as long as they all have different names (case sensitive). Jobs can have any number of levels, as long as it is more than 0, and that the xp required is not 0 or a negative number.
***

## The Icons
You can create custom icons for each of your jobs ! The icons must follow the following rules:
* The file size must be 64x64 pixels, and the file must be a PNG file.
* 
