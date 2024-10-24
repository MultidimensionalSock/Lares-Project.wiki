The core systems of the games are systems that are always active and control elements of gameplay. 

# inventory 
## data structures 
Every possible inventory item is stored in a scriptable object with a custom data structure for the inventory items. 

InventoryItem 

{

int itemID, 

string itemName,

string description, 

Image itemImage,

enum itemType,

enum onUseFunctions

}

* *ItemID:* the unique index assigned to an item that it can be accessed by. 
* *ItemName:* the name of the item in plain English that is shown to the player. 
* *Description:* a description for the use of the object shown to the user via the inventory page. 
* *ItemImage:* image associated with the item that is shown on the inventory page. Possibly also shown to the user when they gain key items.
* *ItemType:* what type of item it is (recovery, material, key) for grouping in the inventory 
* *OnUseFunction:* an enum that links to a function in the InventoryUseFunctions singleton. Each enum links to a different function or a different value pass in for a function that can then quickly be picked from the list, the function will be called from a switch in the classes On use() function. 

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
# save 
