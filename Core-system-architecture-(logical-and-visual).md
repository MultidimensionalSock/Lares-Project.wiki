The core systems of the games are systems that are always active and control elements of gameplay. All of these core elements are what are accessible via the toggleable in game menu. 

The core system object contains two seperate child objects, logical and visual, with logical holding the functionality and data objects and visual controlling the forward facing UI of the game. Logical acts as a feed for the visual side as well as handling its actual mechanic. 

Each mechanic listed below will have its own object it is developed on which will be added as a child to logical, it will then have an associated visual element, some core logical systems may share a visual screen e.g. the weapons logical object is integrated as part of the character page. 

# inventory 
## logical
## data structures 
Every possible inventory item is stored in a scriptable object with a custom data structure for the inventory items. 

InventoryItem 
{
int itemID, 
string description, 
Image itemImage
delegate onUse, 
enum ItemType { Recovery, Materials, KeyItems }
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
# map 
