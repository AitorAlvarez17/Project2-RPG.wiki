# Content
* [GUI Design Document](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#gui-design-document)
* [Menus and HUD](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#menus-and-hud)
* [Flowcharts](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#flowcharts)
* [Art & Feedback](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#art--feedback)
* [Sprites](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#sprites)


# GUI Design Document
This document contains the explanation and examples of the user interface design. We are going to explain the different menus our game is going to contain as well as the HUD.

# Menus and HUD
First, this is the list of the different screens in our game:
1. [Main menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#1-main-menu)
2. [Pause menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#2-pause-menu)
3. [Character menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#3-character-menu)
4. [Battle menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#4-battle-menu)
5. [In-game HUD](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#5-in-game-hud)
6. [Shop Menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#6-shop-menu)
7. [Settings Menu](https://github.com/AitorAlvarez17/Project2-RPG/wiki/GUI-Design-Document#7-settings-menu)


## 1. Main Menu
The main menu will have simple buttons with text. These are the following:
- __Play__: to start a new game or a previously saved game.
- __Settings__: where the player can adjust video or audio settings.
- __Credits__: where the player can find information about the developer team.
- __Exit__: where the player can quit the game.

Screen Layout:
![mainmenu_screen](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/main_menu.png)


## 2. Pause Menu
The pause menu is going to be accessed by pressing ESC. A little menu is going to appear giving the player the following options:
- __Continue__: where the player can resume his or her game.
- __Save__: where the player can save the game.
- __Load__: where the player can load the previous save file.
- __Settings__: where the player can access the settings of the game.
- __Exit to main menu__: where the player can return to the main menu.

Screen Layout:
![pausemenu_screen](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/pause_menu.png)


## 3. Character Menu
This menu is going to include the inventory, stats and equipment of the player. It is going to be accessed by clicking I or TAB. A screen is going to appear with the information about the objects the player is carrying as well as the stats and gear they have. This is all the information this screen is going to display:
- __Inventory__: a list of the items the player has.
- __Stats__: the stats of the player, including level, health and attack.
- __Equipment__: the armor and weapon the character has equipped.

Screen Layout:
![charactermenu_screen](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/character_menu.png)


## 4. Battle Menu
The battle menu, or screen, cannot be accessed. It will only appear when the player is in combat. After a short battle transition, this screen is going to appear. It is going to have any relevant information for the fight.

Screen Layout:
![battlemenu_screen](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/battle_hud.png)


## 5. In-game HUD
THE HUD is not a menu, it is the information displayed in-game which is available to the player. The HUD is only going to contain a minimap to guide the player, and, when there is dialogue, a dialogue box.

Screen Layout:
![battlemenu_screen](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/ingame_hud.png)


## 6. Shop Menu
The shop menu is where the player will be able to sell or buy items with the money they earn in-game. 

Screen Layout:
![shop_menu](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/shop_menu.png)


## 7. Settings Menu
Here, the player will be able to adjust the settings of the game in relation with the graphics, the audio and the control.

Screen Layouts:
![settings_graphics](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/settings_graphics.png)
![settings_audio](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/settings_audio.png)
![settings_controls](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/MenuLayouts/settings_controls.png)


# Flowcharts
These are three flowcharts that explain the navigation through the different menus:

## 1. Main Menu
![mainmenu_flowchart](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/Flowcharts/main_menu.png)

## 2. Pause Menu
![pausemenu_flowchart](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/Flowcharts/pause_menu.png)

## 3. Battle Menu
![battlemenu_flowchart](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/Flowcharts/battle_menu.png)

## 4. Shop Menu
![shopmenu_flowchart](https://github.com/AitorAlvarez17/Project2-RPG/blob/master/docs/GUIDesignDocument/Flowcharts/shop_menu.png)

# Art & Feedback
The artistic approach for the menus and HUD is minimalistic and clean. We are going to use the color palette mentioned in the Art Bible and a design that fits our theme. 

As for feedback, the player is going to have audio and visual feedback. When hovering the mouse or controller over the different options, the buttons are going to change color. When clicking them, there is going to be a sound and a change of color as well.

# Sprites

## Main Design
For the sprites in the game we decided to choose 2 different asset packs: 
- [__Serene Village__](https://limezu.itch.io/serenevillagerevamped), by [Lime Zu](https://limezu.itch.io/).
- [__Fungus Cave__](https://limezu.itch.io/fungus-cave), by [Lime Zu](https://limezu.itch.io/).

## Complementary Design
To decorate and complete our world, we are using a couple of asset packs:
- [__Modern Interiors__](https://limezu.itch.io/moderninteriors), by [Lime Zu](https://limezu.itch.io/).
- [__Tiny Adventure Pack__](https://vryell.itch.io/tiny-adventure-pack-plus), by [Vryell](https://twitter.com/Vryell).
- [__Tiny Farm Pack__](https://vryell.itch.io/tiny-farm-pack),  by [Vryell](https://twitter.com/Vryell).
- [__Tiny Dungeon Pack__](https://vryell.itch.io/tiny-dungeon-pack), by [Vryell](https://twitter.com/Vryell).