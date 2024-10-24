DDOL (dont destroy on load) systems are always active and control elements of gameplay. Data held in DDOL is persistent between gameplay systems (so long as it's saved). 

Data that needs to be referenced between scene loadings or game sessions should be saved to and referenced from DDOL.

Not all objects in the game marked as don't destroy on load count under DDOL e.g. UI 

# inventory 
## data structures 
Every possible inventory item is stored in a scriptable object with a custom data structure for the inventory items. 

InventoryItem 

{
* **Int ItemID** // the unique index assigned to an item that it can be accessed by. 
* **String ItemName** // the name of the item in plain English that is shown to the player. 
* **string Description** // a description for the use of the object shown to the user via the inventory page. 
* **Image ItemImage** // image associated with the item that is shown on the inventory page. Possibly also shown to the user when they gain key items.
* **enum ItemType** //what type of item it is (recovery, material, key) for grouping in the inventory 
* **enum OnUseFunction** // an enum that links to a function in the InventoryUseFunctions singleton. Each enum links to a different function or a different value pass in for a function that can then quickly be picked from the list, the function will be called from a switch in the classes OnUse() function. 

}

Shops may then have a list of itemIDs with an associated buying and selling price for each. 

# quest system 
## data structures 
To make it easier to integrate the quest system with the main menu, it would be good if the quest systems data, at least for the base data about the quests could be stored in a scriptable object. 

Proposed structure: 
- Int quest ID
- String quest name
- String quest description
- string quest steps[]

More can be added to this as needed but ideally at least these should be stored. This will also allow for the save file to save the quest ID and which step it is on to track where the player is in the game easily. 

# settings 
The settings page, like all parts of the UI need to be accessible via keyboard and mouse as well as controller. 

Settings groupings are kept in a list of buttons on the left which when hovered over/ clicked on open to show the full menu for that category on the right side of the screen. 

* Sound 
  *  Change volume of different elements of the game 
* Graphics 
  * Resolution and ration
  * Enabling and disabling visual effects 
  * Screen brightness 
  * Toggles for other graphics settings 
* Gameplay 
  * Game difficulty 
  * Language (optional) 
* Controls 
  * Change key binds 
  * Sensitivity? 
* Exit game 

# save 
When the game is saved it needs to save all of the information held by the DDOL systems which are used to track progression, it also needs to hold player data. 

DDOL is used to hold persistent data. All objects in the game that needs to be saved between sessions need to be reading and writing data to DDOL. Each DDOL system will then save and reload it's data when the player selects to save. 

A suggestion for data saving is using JSON which is supported by unity and used extensively. However this makes the files readable and editable to the player which could cause cheating issues. As the game isn't online or multiplayer this may be less of an issue as it's an issue of how the player wishes to play the game. 
