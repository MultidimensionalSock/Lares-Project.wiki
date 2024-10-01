Core mechanics are components which are always active and control aspects of the gameplay for the player. This includes but is not limited to: inventory, quest system, map, settings, save mechanics, character, etc.

These are always held together split into two parts: core logical and core visible but are both part of the core scene/object. Core logical controls information going into the visual aspect, which includes the HUD and in the toggleable game UI. 

Each part of this should be built as a seperate modules. That appear visually together in the file system via sharing a parent object. 

# inventory 
## logical
## data structures 
Every possible inventory item is stored in a scriptable object with a custom data structure for the inventory items. 

Proposed structure: 
- int itemID 
- string itemName
- image itemImage
- string itemDescription 
- delegate onUse() 

Shops may then have a list of itemIDs with an associated buying and selling price for each. 

# quest system 
## logical
## data structures 
To make it easier to integrate the quest system with the main menu, it would be good if the quest systems data, at least for the base data about the quests could be stored in a scriptable object. 

Proposed structure: 
- Int quest ID
- String quest name
- String quest description
- string quest steps[]

More can be added to this as needed but ideally at least these should be stored. This will also allow for the save file to save the quest ID and which step it is on to track where the player is in the game easily. 
## visual 
# map
## logical 
## visual 
# settings 
## logical 
## visible 
# character 
## logical 
## visible 
# save mechanic 
## logical 
## visible 