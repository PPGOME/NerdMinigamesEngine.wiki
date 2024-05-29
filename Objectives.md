Objectives are a complex, but extremely versatile tool that will take your game from being a normal, non-interactive one to something truly special.

This module is not yet complete, but the current plans and explanations are laid out below so arena creators can get an idea of what they'll have access to.

<u>**What are objectives?**</u>

Objectives are a tool that can be broken down into 2 sub-categories - triggers and actions.

Triggers are simply events. When something happens, they go "Hey! This happened!" and the engine will take that, check what exactly happened, and determine where to go from there.

Actions are what happens when a trigger is, well, triggered. When a trigger happens, the engine will check the arena for any actions tied to that trigger and, if a match is found, will run that action. This may be a bit confusing so here are some examples.

Say I want to end the game if any player dies. Not a great game, but an easy trigger. Just use the trigger called **Player Death**. Now, whenever a player dies, that trigger will run. So now for the action, I want it to end the game. Simply slap the **End Game** action to the objective and boom, any player's death results in the game ending.

But what if I want the game to end, but only when a player from a certain team dies? Well for that we can use filters on the trigger! Use the same as above, but for the trigger, add the filter **From Team** and specify the team name. Now the game will only end when that specific team has a member die.

The list of possible triggers and actions is far too long to list, but below are some ideas for what's possible:

<u>**Triggers**</u>

* Player dies
* Player respawns
* Total kills reached
* All players killed
* On game start
* When specific time reached (in relation to the minigame's clock)
* When timer runs out
* When player changes regions
* When player interacts with block
* Player chats
* When a player's item breaks

<u>**Actions**</u>

* Send a message
* Give item
* Take item
* Give potion effect
* Clear potion effects
* End game
* Play sound
* Start new timer
* Put player into spectator mode
* Paste schematic
* Spawn mob
* Kill mobs
* Display title
* Display action bar

None of the above are final, and you may request any extras if you feel you need them. Please let PPGOME know if you have any questions.