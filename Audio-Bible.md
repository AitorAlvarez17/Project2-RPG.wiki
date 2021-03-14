
# Content
* [Introduction](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#introduction)
* [Audio Pillars](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#audio-pillars)
* [Technology](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#technology)
* [Naming Conventions](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#naming-conventions)
* [Music](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#music)
* [Sound Effects](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Audio-Bible#sound-effects)

# Introduction
In this document we will explain the different audio related aspects of the game. It contains information about the basis of our audio orientation, the music and sound effects key points, technology limitations and the naming conventions rules.

# Audio Pillars
* 8-Bit
* Dynamic
* Situational

# Technology
* **Platform:** PC

* **File Format:** we will be using .wav format for the sound effects and .ogg for the soundtracks.

* **Data Budget:** this game won’t have any limitation on the weight of the sounds.

* **Middleware:** to cut and edit the audio we will use Logic (Mac) and Abbleton (Windows).

# Naming Conventions
**Music:** zone_situation.wav

    Ex: forest_fight.wav, sewers_main.wav

**Sound effects:** entity/action_sfxname_(subcategory).ogg

    Ex: player_levelUp.ogg, action_talk.ogg, action_attack_bow.ogg

# Music
**Style:** 

1. Forest: a beautiful forest, filled with many trees and wildlife. It is a tranquil place, however, some monsters can be found inside.
    - calm, mysterious.

2. Town: a small place with happy and caring people. Adventurers, monster hunters and foreigners are always welcome in here.
    - friendly, vivid.

3. Graveyard: an old and abandoned site above the town. Monsters wander around here with no purpose. They don’t suppose a huge threat to the town.
     - dark, slow.

4. Sewers: a secret area underneath the graveyard. Here, true monsters are hidden, waiting for their master to give the order to attack the town. 
     - underground, dangerous.

5. Battle: battles need to convey the player a feeling of tension and threat.
     - quick, action.

**Instrumentation:** all the existing music from the game will come from pre-existing tracks, with its corresponding license. All tracks will be separated, and later on fused or modified when being implemented in the game.

**Dynamic Range:**

1. Ambience music: during the game, the music that sounds in the background will always remain at the same volume. 

2. Battle music: at the moment of starting an encounter, music’s volume will slightly rise.

3. Low health music: in a battle, if our health bar reaches a certain point, music will begin to play faster.

**Sound Palette**
Music | Situation
------------ | -------------
[forest_start.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/forest_start.wav) | Played during the first conversation between characters, when our character wakes up.
[forest_main.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/forest_main.wav) | Played while the player is inside the forest.
[forest_battle.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/forest_battle.wav) | Played during battles inside the forest.
[town_main.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/town_main.wav) | Played while the player is inside the town.
[town_house.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/town_house.wav) | Played while the player is inside NPC houses inside the town.
[town_blacksmith.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/town_blacksmith.wav) | Played while the player is inside the blacksmith inside the town.
[town_tavern.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/town_tavern.wav) | Played while the player is inside the tavern inside the town.
[graveyard_main.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/graveyard_main.wav) | Played while the player is inside the graveyard.
[graveyard_battle.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/graveyard_battle.wav) | Played during battles inside the graveyard.
[sewers_main.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/sewers_main.wav) | Played while the player is inside the sewers.
[sewers_battle.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/sewers_battle.wav) | Played during battles inside the sewers.
[sewers_boss.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/sewers_boss.wav) | Played during the boss fight inside the sewers.
[sewers_bad.wav](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Music/sewers_bad.wav) | Played when the player finds out who they really are.

# Sound Effects
**Ambience:** no ambience sounds will be needed due to the fact that music will be playing all the time.

**Dynamic Range:** sound effects will have different volumes depending on the kind of sound but individually they won’t vary during the game.

**Sound Palette:**
Sound Effect | Situation
------------ | -------------
[player_footsteps_ground.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/player_footsteps_ground.ogg) | Played when the player walks over ground.
[player_footsteps_stone.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/player_footsteps_stone.ogg) | Played when the player walks over stone.
[player_xpgain.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/player_xpgain.ogg) | Played when the player gains XP points.
[player_lvlup.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/player_lvlup.ogg) | Played when the player gains a level.
[all_death.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/all_death.ogg) | Played when a character dies.
[all_attack.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/all_attack.ogg) | Played when a character attacks.
[action_interact.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_interact.ogg) | Played when the player interacts with an object or person.
[action_talk.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_talk.ogg) | Played when there is a dialogue between characters.
[action_equip_item.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_equip_item.ogg) | Played when the player equips an item.
[action_door.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_door.ogg) | Played when a door opens.
[action_buy.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_buy.ogg) | Played when the player buys an item.
[action_sell.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/action_sell.ogg) | Played when the player sells an item.
[item_use.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/item_use.ogg) | played when the player uses an item.
[item_potion.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/item_potion.ogg) | Played when the player uses a potion.
[menu_travel.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/menu_travel.ogg) | Played when travelling through the menus.
[menu_interact.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/menu_interact.ogg) | Played when interacting with anything from the menus.
[menu_back.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/menu_back.ogg) | Played when leaving from a menu.
[misc_branch_fall.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/misc_branch_fall.ogg) | Played when the tree branch falls.
[misc_puzzle.ogg](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/Output/Assets/Audio/Fx/misc_puzzle.ogg) | Played when a puzzle is completed.

