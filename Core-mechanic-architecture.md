Core mechanics are components which are always active and control aspects of the gameplay for the player. This includes but is not limited to: inventory, quest system, map, settings, save mechanics, character, etc.

These are always held together split into two parts: core logical and core visible but are both part of the core scene/object. Core logical controls information going into the visual aspect, which includes the HUD and in the toggleable game UI. 

Each part of this should be built as a seperate modules. That appear visually together in the file system. 