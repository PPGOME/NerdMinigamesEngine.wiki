The storage module involves any of the blocks mentioned below. It allows you to specify what can appear in specific storage blocks and the chances of them doing so.

Possible blocks:
* Barrel
* Blast furnace
* Brewing stand
* Chest
* Crafter (1.21, not on the engine's version yet)
* Dispenser
* Dropper
* Furnace
* Hopper
* Shulker box
* Smoker

When you open the GUI for this module you'll see that the layout is different compared to the past ones. It has a book and quill in the top! In regards to how past functionality worked, the 4 buttons on the bottom work exactly the same as they did before.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/a6cad570-3035-4d93-b21e-efea1e2c27c9)

Make sure you have your storage block placed in the world somewhere, then, when ready, click the nametag to start creating a new storage block.

You'll be met with this GUI. There's not a lot, is there? You have your cancel and confirm buttons, but that's about it apart from a chest in the middle. That chest, when clicked, will close the GUI and you'll need to click on a chest in your arena. That chest will then be bound to your arena as a storage block and cannot be broken or opened, apart from deleting the record of its existence from your arena through the next step.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/ad9d2517-cd82-4bd2-a9ff-4db45493e70a)

Now, just confirm the storage with the green button and you'll be brought back to the storage list. When you hover over anything in the list, it will show you the coordinates of the storage block. Unlike in previous modules, clicking the item in the list will *not* open up the edit GUI. Instead, click the book and quill in the top of the list GUI and the GUI will close. Click the storage block in the world that you want to edit, then a new GUI will appear. This is the edit GUI for this storage block.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/f1203d59-df99-41bc-a78d-9c83cb5ca8a0)

Clicking the middle button at the top, which in that screenshot is a barrel, will allow you to change the storage block that's being affected. Click on any other non-registered storage block, like before, to swap it over.

The diamond will bring you to a new GUI - a list of items in this storage block. The GUI is the same as ever, so click the nametag in the bottom to add a new item. This GUI is familiar, as it's the items GUI from the items module. From here, you can select an existing item or add a new one Selecting an existing one will bring you to this new GUI where you can specify the individual item properties.

![image](https://github.com/PPGOME/NerdMinigamesEngine/assets/67039523/88684d9c-7b1c-40ea-915b-78f1a2b692a0)

The item icons aren't correct at the time of writing, but will be corrected soon. The item chosen is reduced to 1, regardless of the count beforehand. Please use the bottom left and bottom middle buttons to select the minimum item count and maximum item count. This will create a range and the number of items generated will be a % based on how many items are selected. For example, a minimum of 1 and a maximum of 5 will have a 20% chance to generate 1 item, 20% for 2, and so on. This aspect may be made more complex in the future.

Lastly, the chance button indicates the chance that this item even has to show up in the storage block.

An item can only be selected once. Create multiple items in the items module of the same type if you want to do more complex things.