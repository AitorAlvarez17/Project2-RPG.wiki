# Content

- [Introduction](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#introduction)
- [Technical Goals](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#technical-goals)
- [Target Platform and Hardware](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#target-platform-and-hardware)
- [Development Tools](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#development-tools)
- [Performance Budget](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#performance-budget)
- [Coding Conventions](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#coding-conventions)
- [External Libraries](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#external-libraries)
- [Build Delivery Method](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#build-delivery-method)
- [Version List](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#version-list)



# Introduction

The purpose of this document is to outline the project in terms of the tech stack that will be used. It will serve as a reference point to all team members during the development process. The rules specified in this document must be followed in order to circumvent certain problems that may arise during the development of the game.

# Technical goals

This project serves as a way to put into practice all we have learned during the last two years of university. Therefore, the technical goals will be:

- Tile based orthogonal view with different areas. These levels will be built using Tiled and loaded into the game from file on runtime.
- Reactive UI for battle scenes, shops and game menus.
- Random events and quests to provide the player with the change to progress.
- Game state saving and loading.
- Enemy battle AI.

# Target Platform and Hardware

- The game will be developed using C++

- The target platform will be Windows

  | Hardware | Minimum requirements |
  | -------- | -------------------- |
  | CPU      | Intel Core i3        |
  | GPU      | Integrated           |
  | Memory   | 200MB                |
  | Storage  | 200MB                |

# Development Tools

- Visual Studio 2019 for programming.
- Tiled for level design.
- Optick for profiling.
- Adobe Photoshop and Illustrator for art.
- Notion for project management.
- GitHub for version control.

# Performance Budget

The game will have the following performance specifications:

- Resolution: 1280x720p@60FPS, both windowed and full screen.
- Memory usage under 200MB.
- Keyboard and Gamepad both supported for input.
- VSync support.

# Coding Conventions

Here it is a list with some of the conventions used in this project template. It is important that all developers in the team follow the same conventions.

## C++ Coding Style Conventions

Code element | Convention | Example
--- | :---: | ---
Defines | ALL_CAPS | `#define PLATFORM_DESKTOP`
Macros | ALL_CAPS | `#define MIN(a,b) (((a)<(b))?(a):(b))`
Variables | lowerCase | `int screenWidth = 0;`
Local variables | lowerCase | `Vector2 playerPosition;`
Global variables | lowerCase | `bool fullscreen = false;`
Constants | lowerCase | `const int maxValue = 8`
Pointers | MyType* pointer | `Texture2D* array;`
float values | always x.xf | `float value = 10.0f`
Operators | value1 * value2 | `int product = value * 6;`
Operators | value1 / value2 | `int division = value / 4;`
Operators | value1 + value2 | `int sum = value + 10;`
Operators | value1 - value2 | `int res = value - 5;`
Enum | TitleCase | `enum TextureFormat`
Enum members | ALL_CAPS | `UNCOMPRESSED_R8G8B8`
Struct | TitleCase | `struct Texture2D`
Struct members |lowerCase | `texture.id`
Functions | TitleCase | `InitWindow()`
Class | TitleCase | `class Player`
Class Fields | lowerCase | `Vector2 position`
Class Methods | TitleCase | `GetPosition()`
Ternary Operator | (condition)? result1 : result2 | `printf("Value is 0: %s", (value == 0)? "yes" : "no");`

 - Project uses aligned braces or curly brackets:
```c
void SomeFunction()
{
   // TODO: Do something here!
}
```

 - Project uses **TABS** instead of 4 spaces.

 - Trailing spaces MUST be avoided!
 
## Files and Directories Naming Conventions
 
  - Directories will be named using `TitleCase` : `Assets/Audio/Music`
  
  - Files will be named using `snake_case`: `main_title.png`
  
  _NOTE: Avoid any space or special character in the files/dir naming!_
  
  ### Directories Organization:
  
Files should be organized by context and usage in the game, think about the loading requirements and put all the assets that need to be loaded at the same time together.

Here an example, note that some assets require to be loaded all at once while other assets require to be loaded only at initialization (gui, font).
  
```
Assets/Audio/Fx/long_jump.wav
Assets/Audio/Music/main_theme.ogg
Assets/Screens/Logo/logo.png
Assets/Screens/Title/title.png
Assets/Screens/Gameplay/background.png
Assets/Characters/player.png
Assets/Characters/enemy_slime.png
Assets/Common/font_arial.ttf
Assets/GUI/gui.png
```

Use descriptive names for the files, it would be perfect if just reading the name of the file, it was possible to know what is that file and where it fits in the game.

# External libraries

- [C++ STL](https://www.cplusplus.com/reference/stl/)
- [SDL](https://www.libsdl.org/)
- [PugiXML](https://pugixml.org/)
- [Optick](https://optick.dev/)

# Build delivery method

Builds will be delivered using the GitHub releases system. The build process will be automated using GitHub actions.

# Version list

- Vertical slice: All game systems implemented and a short playable version that demonstrates all of them.
- Alpha: A fully playable version of the game.
- Gold: A completely polished final version of the game.