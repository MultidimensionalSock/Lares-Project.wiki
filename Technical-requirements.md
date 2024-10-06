# Engine
The game is being developed with Unity 2022.3.4f1. 

# file formats
3d models: FBX

audio: WAV/ MP3

images: PNG

# branching structure 
branches all perform a different function in the project for organization purposes. There is an order that branches are pushed to ensure they work correctly before being integrated into the main project 
| Branch name | Purpose | merge into | pull from |
| ----------- | ------- | ---------- | --------- |
| master | most recent version of the project that is fully working, releasable | N/A | N/A |
| develop | integration of new features for user acceptance testing and performing test cases | master | N/A |
| features/ | brand new features being developed | develop | master |
| bug/ | bug fixes | develop | branch of the bug |
| misc/ | not features and not bugs | develop | master | 

# level hierarchy 

# folder structure
Assets 
---Art
-----Area 
--------Models 
--------Materials 
--------Textures
Audio 
---Music
---Sound effects
Battle System
---AI 
------Tools 
------Scripts
---Battle Scripts 
---Player 
---Level
---Packages
---Mechanics 
------Mechanic name 
---------Scripts 
---------UI
---DDOL Mechanics


# coding standards