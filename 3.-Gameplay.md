# Core Gameplay Loop 
![Gameplay Loop Image](https://github.com/user-attachments/assets/3962a87e-4711-48b7-965c-84006b6f0dfd)

# Controls
![Control Layout Image](https://github.com/user-attachments/assets/8876e30d-eef9-45b8-b944-c49a2486cc2e)

# Mechanics and Features 

## Quest System
The Quest System is not like that of a tradition modern game - information is not freely given.

One must ascertain information through several means:
- Questioning of individuals;
- Gaining the trust of townsfolk;
- Environmental storytelling;
- and more.

Quests and Side Quests may not be easily findable, with leads coming about from other townsfolk or a posting on a job board, for example.
Quests with a known location will be marked on the map and the quest-giver - be it a person or a notice - will be made clear to the player.
The Main Quest will be somewhat guided so that the player will always be given ample opportunity to complete it.
Side Quests will typically be harder to locate, with emphasis being placed on interacting with the world to find out more.

The Quest Log will update Quests with information that the player is given - this can mean if the player does not prompt for more information,
they can be left with only a vague clue on where to go or what to do.

## Items
There are multiple ways to gain items: shops, quests, drops from enemies, harvesting and from chests found around the world.

Items will be available only through means that make sense, such that, for example, you won't get a sword from chopping down a tree.
Items will have variable drop rates depending on the rarity and type of item.

The types of items that will be available in game are:
- **Recovery Items** - Items which can affect your battle stats.
- **Material Items** - Raw materials that may be needed for quests or weapon leveling.
- **Key Items** - Special items that are reserved for quest items or not classified as either a Recovery or Material item.
- **Information** - Items that give information about the world. Can be found through interacting with the world or can be looted.

## Economy 
Money and Materials make up the game's economy.

Money is primarily used for purchasing new equipment like weapons and armour and materials are primarily used for weapon levelling and quests.

## Branching Dialogue
The player will be able to have deep conversations with individuals when the need arises. 
The player will be able to select from several dialogue options to steer the course of a conversation and dig up information from a person.

# Battle System

## Statistics
- **Level** - The Level the character is at. This affects the base stats of a character according to a modifier set by the Level. (max 100)
- **HP** - How much health a character has, in base stats this defines Max HP. (max 10000)
- **SP** - Seri Points define a limit on how much Seri a character can use, each Seri attack uses a different amount of SP. (max 100)
SP can be recovered through physical attacks or resting.
- **EXP** - Experience - TBD
- **P. ATK** - Physical Attack affects how much damage melee attacks do, this value is affected by the equipped weapon's stats. (max 200)
- **P. DEF** - Physical Defense affects how much damage is taken from a melee attack. (max 200)
- **S. ATK** - Seri Attack affects how much damage Seri attacks do, this value is affected by the equipped weapon's stats. (max 200)
- **S. DEF** - Seri Defense affects how much damage is taken from Seri attacks. (max 200)
- **Agility** - Agility affects speed and response time in order to parry attacks.
- **Luck** - Luck affects the chance for a Critical Attack.

## Battle Equations 
![image](https://github.com/user-attachments/assets/9d86c93c-e99c-41e1-88ee-9d8191c885b5)
![image](https://github.com/user-attachments/assets/5236a9d0-66ea-49c8-b41e-72ef71174518)
![image](https://github.com/user-attachments/assets/4b286c87-7192-47b3-a1ff-c915f606f229)


# Progression Systems

## Character Leveling 
The player can level up by gaining EXP, each Level has a different EXP threshold; the higher your level is, the more EXP is required. 

Ways to obtain EXP:
- Completing Quests - Completing Quests will reward the player with EXP.
- Fighting Enemies - Fighting enemies rewards EXP; how much is rewarded is dependent on the enemy's relative level as well as the difficult chosen.

## Weapons and Weapon Leveling
Weapons have two modifiers - P.ATK and M.ATK. Leveling weapons can increase these modifiers.

Leveling up a weapon requires both Money and Materials. The amount of each required depends on the weapon itself as well as the amount modified.

# Failure Conditions
In the case a Player loses their HP, they are reset to the most recent Checkpoint.