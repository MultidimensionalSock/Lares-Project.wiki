The core systems of the games are systems that are always active and control elements of gameplay. 

# inventory 
## logical
## data structures 
Every possible inventory item is stored in a scriptable object with a custom data structure for the inventory items. 

InventoryItem 
{
int itemID, 
string itemName,
string description, 
Image itemImage,
enum itemType,
enum onUse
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

# character 
# settings 
# save 
# information 
# map?
