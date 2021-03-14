# Content
* [Introduction](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#introduction)
* [Game Pillars](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#game-pillars)
* [Narrative Structure](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#narrative-structure)
* [Controls & Gameplay Features](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#controls--gameplay-features)
* [Map](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#map)
* [Stats Definition](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#stats-definition)
* [Quests](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#quests)
* [Puzzles](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#puzzles)

# Introduction
In this document you will find an in depht description of all the design process of the game, including the core pillars, the story plot, the main features and controls as well as the stats, quests and puzzles explained. This is a document that will be evolving throughout the entire development process in order to perfect all the design aspects.

# Game Pillars
- **Story**: This is a heavily story focused game. The whole development is built around the narrative.
- **Combat**: The main mechanic of the game is combat. In order to level up and win money, the player must combat the different enemies that can be found throughout the entire map. 
- **Mystery**: The main story of the game is a mystery to the characters and players so, by following certain quests, they are able to solve the mystery and finish the game.
- **Puzzle solving:** There are a total of three puzzles throughout the game and they are an intellectual challenge to the player, since the solution is not provided in the game.
- **Exploring**: There are items scattered around the map and players can only find them if they explore outside of the quests.

# Narrative Structure
I wake up after a sudden movement. I can notice someone is shaking me and asking me to wake up. When I open my eyes, I see a small, funny-looking man, smiling at me. He seemed surprised I finally woke up. Suddenly, I notice a piercing pain striking in my head. What is going on? I look around me and all I see are trees. My pockets are empty and I’m covered in leaves and dirt.

It seems like this stranger is also confused about what is happening. I ask him who he is, and he answers that his name is Tyhma. For some reason, his name and his round face seem familiar, but I can’t remember meeting him. He asks about me, and I tell him my name is Toisto. After saying my name, I realize that I don’t remember anything else about me. My mind is completely wiped out.

...

To continue reading click [here](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/story_plot.md).

# Controls & Gameplay features
- The objective of this game is to break the loop, and players can do so by writing in the diary right after discovering the truth and before losing the memory again. This way, next time they lose the memory they know exactly what their purpose  is without having to repeat the loop and risking losing the memory again.
- The game has turn-based combats, which involve the main character’s party (main character + second hand) and the monster they are battling against.
- The type of attacks the player uses depends on the class of its character. There are three classes: wizard, warrior and archer, which players choose at the beginning of the first battle. In case of being a wizard,  the attack is magic spells. If the player chooses a warrior, the attack is done with any melee weapon. If the character is an archer, the attack is done with any distance weapon.
- All enemies have a certain level which is displayed on top of them. Players can only fight a monster with either the same or less level than themselves.
- To level up, players must either fight enemies, finish quests or buy better gear. In order to achieve the next level players must obtain 100 experience points. The greater the level of difference between the player and the defeated enemy, the more the experience points obtained.
- At the beginning of every loop, the only way to gain money is by finishing the first quest, but once players finish said quest, they unlock the ability to obtain money by killing enemies, which they can use to buy new things at the smithy.
- It is possible to sell your gear at the smithy as well as it is to buy it.
- Players have a health bar, which decreases when battling. Once the health reaches zero, there are two possible options: if they are doing a quest they will need to start it over, if they are exploring on their own they will get teleported to the beginning of the area they are (woods, town, cementery or sewers).
- If in a battle, only one of the two players die, the other character will continue the attack. In case that only the non-playable character dies, after fighting, the player has to go to the inn, where the other character will be waiting.
- To gain more hp without having to die, players can either go to the inn and buy a drink or explore to try and find an hp potion.

Mouse and keyboard controls:
- **w:** to move forward
- **s:** to move backwards
- **d:** to turn right
- **a:** to turn left
- **esc:** to open the pause menu
- **e:** to interact
- **tab/i:** to open the character menu

Gamepad controls:
- **left thumbstick:** to move around
- **start:** to open the pause menu
- **x/a:** to interact
- **left arrow:** to open the character menu

# Map
There are four main areas that the player will be able to explore during the game: the forest, the town, the graveyard and the sewers. These are all connected to add up to the immersion of the player in the world.

## Forest
This is the starting area, where the player wakes up, faces their first enemies and later on returns for the completion of sidequests. It is in this area where every story ends, both the loop ending or the true ending.

![Forest](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/map_forest.png)

## Town
Second main area of the game. Here the player will be able to interact with NPC's, get quests from the tavern and also buy better equipment in the blacksmith.

![Town](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/map_town.png)

## Graveyard
The graveyard, above the town, is designed after a religious cross and it is a place filled with skeletons, where the player will go for a quest, and discover that there is a secret entrance to the sewers, a place not known by anyone.

![Graveyard](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/map_graveyard.png)

## Sewers
This is the last main area, after completing the graveyard puzzle the player discovers this place, filled with far worse enemies than the graveyard. It is also the place where we find out who we really are.

![Sewers](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/map_sewers.png)

## Full Map

![Map](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/map_all.png)

# Stats Definition
## Characters stats

| Character       | Life   |
| --------------- | ------ |
| Wizard Toisto   | 40 hp  |
| Warrior Toisto  | 60 hp  |
| Archer Toisto   | 50 hp  |
| Tyhma           | 50 hp  |

## Characters abilities

| Character       | Ability                | Ability description                                              | Stats  | Availability      |
| --------------- | ---------------------- | ---------------------------------------------------------------- | ------ | ----------------- |
| Wizard Toisto   | Cursing Orb            | Hurts the enemy and decreases its life                           | -2 hp  | Every turn        |
|                 | Rejuvity Spell         | Increases the player's life                                      | +3 hp  | Every 3 turns     |
|                 | Infinity Thorns        | Hurts the enemy and decreases its life a little bit every turn   | -1 hp  | Once every battle |
| Warrior Toisto  | Sword Slash            | Hurts the enemy and decreases its life                           | -2 hp  | Every turn        |
|                 | Indestructible Shield  | Decreases the next enemy attack                                  | -2 ad  | Every 3 turns     |
|                 | Sublime Smite          | Hurts the enemy and decreases its life                           | -4 hp  | Every 3 turns     |
| Archer Toisto   | Swift Shot             | Hurts the enemy and decreases its life                           | -2 hp  | Every turn        |
|                 | Heart Struck           | Paralyzes the enemy during two turns                             |        | Every 10 turns    |
|                 | Hawk's Eye             | Hurts the enemy and decreases its life                           | -4 hp  | Every 3 turns     |
| Tyhma           | Paper Shot             | Hurts the enemy and decreases its life                           | -1 hp  | Every turn        |
|                 | Stone Shot             | Hurts the enemy and decreases its life                           | -2 hp  | Every 3 turns     |
|                 | Diamond Shot           | Hurts the enemy and decreases its life                           | -4 hp  | Every 5 turns     |

## Items stats

| Item        | Stats      |
| ----------- | ---------- |
| Money pouch | 10 coins   |
| Money bag   | 50 coins   |
| Money chest | 100 coins  |
| XP potion   | 30 xp      |
| HP potion   | 30 hp      |

## Gear
Every gear object has 5 variations which modify the stats.

| Type       | Color  | Stats         |
| ---------- | ------ | ------------- |
| Common     | Grey   | +0 ad/+0 hp   |
| Rare       | Green  | +2 ad/+2 hp   |
| Epic       | Blue   | +4 ad/+4 hp   |
| Mythic     | Purple | +8 ad/+8 hp   |
| Legendary  | Yellow | +12 ad/+12 hp |

### Armor
| Class   | Object     | Stats  |
| ------- | ---------- | ------ |
| Wizard  | Wizard hat | +3 hp  |
|         | Cloak      | +5 hp  |
|         | Leggings   | +2 hp  |
|         | Boots      | +3 hp  |
| Warrior | Helmet     | +3 hp  |
|         | Chestplate | +5 hp  |
|         | Pants      | +2 hp  |
|         | Boots      | +3 hp  |
| Archer  | Hood       | +3 hp  |
|         | Vest       | +5 hp  |
|         | Leggings   | +2 hp  |
|         | Boots      | +3 hp  |

### Weapons
| Class          | Object           |
| -------------- | ---------------- |
| Wizard Toisto  | Enchantment Book |
| Warrior Toisto | Sword            |
| Archer Toisto  | Bow and Arrows   |
| Tyhma          | Slingshot        |

### Accessories
| Class   | Object          | Object description                  | Stats  |
| ------- | --------------- | ----------------------------------- | ------ |
| Wizard  | Fire ring       | Damages the enemy during a 5 turns  | -2 hp  |
|         | Ice ring        | Freezes the enemy during one turn   |        |
|         | Poison ring     | Reduces the enemy's attack          | -2 ad  |
|         | Thunder ring    | Increases the player's attack       | +2 ad  |
| Warrior | Fire blade      | Damages the enemy during a 5 turns  | -2 hp  |
|         | Ice blade       | Freezes the enemy during one turn   |        |
|         | Poison blade    | Reduces the enemy's attack          | -2 ad  |
|         | Thunder blade   | Increases the player's attack       | +2 ad  |
| Archer  | Fire arrows     | Damages the enemy during a 5 turns  | -2 hp  |
|         | Ice arrows      | Freezes the enemy during one turn   |        |
|         | Poison arrows   | Reduces the enemy's attack          | -2 ad  |
|         | Thunder arrows  | Increases the player's attack       | +2 ad  |

## Enemies
Both the enemy's health points and attack damage are related to its level. 

# Quests
There are three quests in UnderEvil, two given by npc characters and one given by the story itself.

The first quest is given by the innkeeper. In this quest, the player has to go to the cementery and kill all the skeletons that are roaming around in order to gain some money.

In the second quest, given by the blacksmith, the player has to go back to the woods, collect some wood and bring it back to the smithy in exchange for money.

Finally, the third quest is given after the second hand, Tyhma, is kidnapped by a monster. In this quest, the player has to follow the monster who captured their friend and free him by solving a puzzle (explained [here](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Game-Design-Document#puzzles)).

# Puzzles
There are three puzzles in total in the game. The first one can be found at the cemetery and it opens the entrance to the sewers. In order to solve the puzzle, players must touch the graves of the cemetery in a certain order. In case that they touch the correct grave an affirmation sound effect will play, but if the grave is not the one the player is supposed to touch, a sound effect indicating that it is incorrect will play and the player will have to start over. After touching all the graves in the correct order, the entrance will open.

![image](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/puzzle_1.PNG)

The second puzzle is located at the sewers, after the second hand is kidnapped by a monster. The cage where the players’ friend is locked in can be unlocked with a pin, which is written on a poster on the wall. To successfully solve the puzzle, players can’t be caught by the guard monster and to avoid being seen they must hide behind a box that can be found in the room. The guard always follows the same path, so that players can anticipate its movements. After marking the correct pin, both the player and the second hand must sneak out of the room.

![image](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/puzzle_2.PNG)

The third and final puzzle can be found once the loop has been broken and the player is trying to acquire the magic gem. The gem is embedded in a rock and in order to get it out players must decode a text. This text is written in a foreign language and a paper with our alphabet translated into the other language can be found in the diary. Players must grab said paper and use it to decrypt the message. Once written, the gem will pop out of the rock.

![image](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/gamedesigndocument/puzzle_3.PNG)