# Introduction
Scripting is a combination of **#IF**, **#ACT**, **#ELSEACT**, **#SAY**, **#ELSESAY** and **#INCLUDE** commands. The commands are not case sensitive so you do not need to worry about using a consist format throughout but it may be easier for yourself or other users to read your scripts if you do so. The scripting has now been coded so that your methods also known as 'pages' must start with an '@' symbol and the link from another #ACT command or #SAY button must follow this format also. All scripts must start with a method named [@main] as this is the first thing the code looks for when an NPC has been triggered.

## IF Commands
* **CHECKGOLD** [operator] [value] Checks if player has (=,<,>,!=, =<, =>) X gold in their bag.
* **CHECKITEM** [itemname] [quantity]  Checks if player has the item of X quantity in their bag.
* **CHECKGENDER** [Male/Female]  Checks if player gender matches argument.
* **CHECKCLASS** [Warrior/Wizard/Taoist/Assassin/Archer]  Checks if player class matches argument.
* **DAYOFWEEK** [Day]  Checks if it is (MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY).
* **HOUR** [number]  Checks if the server time is x o'clock (0-23).
* **MIN** [number]  Check if server time is x minutes of each hour (0-59).
* **CHECKNAMELIST** [NameList.txt]  Check if player is in a namelist.
* **ISADMIN**  Checks if player is a GameMaster.
* **CHECKPKPOINT** [operator] [value]  Check if player has (=,<,>,!=, =<, =>) X PK points.
* **CHECKRANGE** [300] [300] [5]  Checks the player is standing within 5 steps of co-ordinates 300,300.
* **CHECK** [110] 1  Checks if flag has been set or not, either 0 or 1. DO NOT REMOVE [] around flag.
* **CHECKHUM** [amount] [map name] [instance]  Checks there are at least X amount of players on the map.
* **CHECKMON** [amount] [map name] [instance]  Checks there are at least X amount of mobs on the map.
* **LEVEL** [operator] [level] Checks if your level is (=,<,>,!=, =<, =>) x.
* **RANDOM** [number] Checks a random number from what you specify (ie RANDOM 5 = 20% chance of success).
* **GROUPLEADER** Checks if you're a group leader.
* **GROUPCOUNT** [operator] [amount] Checks if you have (=,<,>,!=, =<, =>) x group members.
* **PETCOUNT** [operator] [amount] Checks if you have pets (=,<,>,!=, =<, =>) amount x.
* **PETLEVEL** [operator] [level] Checks if your pets are (=,<,>,!=, =<, =>) level x.

## ACT Commands
* **MOVE** [map filename] Moves player somewhere on map.
* **INSTANCEMOVING** [mapfilename] This takes you to the first instance of your chosen map with random coords.
* **INSTANCEMOVING** [mapfilename] [instance] This takes you to a specified instance of your chosen map with random coords.
* **INSTANCEMOVING** [map filename] [x_coord] [y_coord] This takes you to the first instance of your chosen map at the chosen coords.
* **INSTANCEMOVING** [map filename] [instance] [x_coord] [y_coord] This takes you to a specified instance of your chosen map at the chosen coords.
* **GIVEGOLD** [amount] This gives to the player a specified amount of gold.
* **TAKEGOLD** [amount] This takes from the player a specified amount of gold.
* **GIVEITEM** [itemname] [quantity] This gives an item of X quantity to the player.
* **TAKEITEM** [itemname] [quantity] This taken an item of X quantity from the player.
* **GIVEEXP** [charname] [quantity] This gives a set player a set amount of experience.
* **GIVEPET** [mobname] [quantity] [0-7] This gives a specified number of monsters of a specific level (0-7) to the player.
* **CLEARPETS** Kills all the players pets
* **GOTO** @TEST Allows you to jump to the @TEST block in the NPC script.
* **ADDNAMELIST** [NameList] Adds players name to specified name list.
* **DELNAMELIST** [NameList] Removes the players name from the specified name list.
* **CLEARNAMELIST** [NameList] This deletes all entries in the specified name list.
* **GIVEHP** [value] Gives a specificied amount of HP to the player.
* **GIVEMP** [value] Gives a specificied amount of MP to the player.
* **CHANGELEVEL** [level] Changes player level to specified amount.
* **SETPKPOINT** [points] Sets the PK points specified to the player.
* **CHANGECLASS** [class] Change players class to specified class e.g. (Warrior/Wizard/Taoist/Assassin/Archer).
* **CHANGEGENDER** [gender] Change players gender to specified class e.g. (Male or Female).
* **GIVESKILL** [Skillname] [level] Adds the specified skill at the specified level into the players skill list.
* **SET** [110] 0|1 Sets flag 110 to (1-true) or (2-false) for each current player. DO NOT REMOVE [] around flag. 
* **TIMERECALL** [time] Recalls player back to the location of trigger once timer reaches 0. Time is measured in seconds.
* **TIMERECALLMAP** [@page] Calls a script block (ie [@FINISHED]) as soon as you've been recalled from timerecall.
* **BREAKTIMERECALL** Breaks any TIMERECALL currently in place when command is executed.
* **PARAM1** [mapname] [instance] Defines parameters for MONGEN command.
* **PARAM2** [x coord] Defines parameters for MONGEN command.
* **PARAM3** [y coord] Defines parameters for MONGEN command.
* **MONGEN** [mob name] [mob count] Spawns specified monsters of specified amount at location specified in PARAM 1, 2 and 3.
* **MONCLEAR** [mapname] [instance] Clears ALL monsters currently on the specified map.
* **GROUPRECALL** Recalls all players in the players group to player.
* **GROUPTELEPORT** [mapname] Teleports all of the players group to the specified map.
* **GROUPTELEPORT** [mapname] [instanceNumber] Teleports all of the players group to the specified map instance.
* **GROUPTELEPORT** [mapname] [x coord] [y coord] Teleports all of the players group to the specified map at the specified coords.
* **GROUPTELEPORT** [mapname] [instanceNumber] [x coord] [y coord] Teleports all players in group to the specified instance at the specified coords.
* **TIMERECALLGROUP** [seconds] Activates time recall for everyone in players group.
* **TIMERECALLGROUPPAGE** [@page] Calls script block to all players in group after group has been recalled.
* **DELAYGOTO** [seconds] [@page] Moves to specified script block after specified time. Time is measured in seconds.
* **LINEMESSAGE** ["message"] [Type] Displays the specified message in quotes "" to the player locally based on the chosen type argument: ( Announcement, Hint, System, Normal, Shout, Guild, Group, Experience, WhisperIn, WhisperOut)