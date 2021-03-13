#### Index

- [Introduction](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#introduction)
- [Technical Goals](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#technical-goals)
- [Target Platform and Hardware](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#target-platform-and-hardware)
- [Development Tools](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#development-tools)
- [Performance Budget](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#performance-budget)
- [Coding Conventions](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#coding-conventions)
- [External Libraries](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#external-libraries)
- [Build Delivery Method](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#build-delivery-method)
- [Version List](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Tech-Design-Document#version-list)



#### Introduction

The purpose of this document is to outline the project in terms of the tech stack that will be used. It will serve as a reference point to all team members during the development process. The rules specified in this document must be followed in order to circumvent certain problems that may arise during the development of the game.

#### Technical goals

This project serves as a way to put into practice all we have learned during the last two years of university. Therefore, the technical goals will be:

- Tile based orthogonal view with different areas. These levels will be built using Tiled and loaded into the game from file on runtime.
- Reactive UI for battle scenes, shops and game menus.
- Random events and quests to provide the player with the change to progress.
- Game state saving and loading.
- Enemy battle AI.

#### Target Platform and Hardware

- The game will be developed using C++

- The target platform will be Windows

  | Hardware | Minimum requirements |
  | -------- | -------------------- |
  | CPU      | Intel Core i3        |
  | GPU      | Integrated           |
  | Memory   | 200MB                |
  | Storage  | 200MB                |

#### Development Tools

- Visual Studio 2019 for programming.
- Tiled for level design.
- Optick for profiling.
- Adobe Photoshop and Illustrator for art.
- Notion for project management.
- GitHub for version control.

#### Performance Budget

The game will have the following performance specifications:

- Resolution: 1280x720p@60FPS, both windowed and full screen.
- Memory usage under 200MB.
- Keyboard and Gamepad both supported for input.
- VSync support.

#### Coding Conventions

- [Coding conventions](https://github.com/AitorAlvarez17/Project2-RPG/wiki/Code-Conventions)

#### External libraries

- [C++ STL](https://www.cplusplus.com/reference/stl/)
- [SDL](https://www.libsdl.org/)
- [PugiXML](https://pugixml.org/)
- [Optick](https://optick.dev/)

#### Build delivery method

Builds will be delivered using the GitHub releases system. The build process will be automated using GitHub actions.

#### Version list

- Vertical slice: All game systems implemented and a short playable version that demonstrates all of them.
- Alpha: A fully playable version of the game.
- Gold: A completely polished final version of the game.