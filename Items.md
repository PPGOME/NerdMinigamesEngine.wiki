The item module allows you to give items to players during a round through respawning, storage blocks, or objectives. It's important to follow the instructions here and read all of the items carefully.

The items list GUI looks the same as the teams one, so the buttons won't be explained. See the teams tab if you need a refresher.

Before opening the item creation GUI, make sure to have the item you want in your inventory. **Whatever you have in that slot is exactly what will go into the arena system. This includes name, enchantments, NBT, and the amount of items**. When ready, open the GUI.

This is the item creation GUI. The buttons are explained below.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/6d8476dc-6f2b-4161-a51c-87ad121b56b9)

* Top glass panes - Cancel/confirm, same as before.
* Leather chestplate - Assign team (must use exact name).
* Nametag - Set item's spawn chance for that team. Must be a number between 0 and 100 with no negatives or decimals.
* Red stained glass pane - Selects whether or not the specified item is the currency that will be awarded at the end of the game.

You may notice that there's no button to select an item, and you'd be correct. Just click the item in your inventory to have it selected as the item to use. You can change it by clicking another item if need be.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/437016d3-7b00-4ad6-9f4e-026c2cae156c)

The team and chance parameters are only really for if you want this item to be given to players on a team whenever they respawn. **This may be removed in favour of an objective down the road**. Just select the team and then the chance that this item will be given on respawn.

The currency option is what will help bridge your arena in with the rest of the minigames server. The toggle will only work if no other items have been selected for this. If you are making this item your arena's currency, please ensure it is the same currency that your minigame standards state, and that the item amount is 1.