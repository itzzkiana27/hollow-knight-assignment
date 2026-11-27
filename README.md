# Hollow Knight — 2D Action-Platformer

A graphical desktop action-platformer inspired by **Hollow Knight**, developed individually in Java using the **libGDX** framework. The project was created as a university programming assignment, with an emphasis on object-oriented design, gameplay systems, and separating game logic from rendering.

## Gameplay Features

- **Platforming:** responsive movement, jumping, double jumping, dashing, wall sliding, and wall jumping.
- **Combat:** directional Nail attacks, hit detection, damage handling, and knockback.
- **Abilities:** Soul-based abilities, including ranged and area attacks.
- **Enemies:** multiple enemy types with distinct behaviours.
- **Boss encounter:** a multi-phase False Knight fight with different attacks, reactions, and a stun phase.
- **World interaction:** Tiled maps, room transitions, hazards, breakable walls, and interactive characters.
- **Charms:** an inventory of equippable charms that modify gameplay.
- **Progression:** achievements and persistent save slots.
- **Game interface:** main menu, settings, guide, achievements, in-game HUD, pause, and end-game screens.
- **Customization:** configurable controls, audio and brightness settings, language selection, and menu themes.

## Screenshots

### Main Menu
![Hollow Knight-inspired game main menu](main_menu.png)

### Settings and Customization
![Settings screen showing audio, brightness, language, theme, and control options](setting.png)

### Boss Encounter
![False Knight boss encounter](boss.png)

### Platforming Gameplay
![Platforming gameplay scene](gameplay.png)


## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 26 | Programming language and compilation target |
| libGDX 1.14.2 | 2D game framework |
| LWJGL 3 | Desktop windowing and graphics backend |
| Gradle 9.5.1 | Build and dependency management |
| Tiled (TMX) | Tile-based world and level data |
| SQLite JDBC | Database support |
| libGDX FreeType | Font support |
| TenPatch | UI skin and scalable interface elements |

## Architecture

The project uses a multi-module Gradle structure:

- **core** — shared game code, including models, controllers, screens, world logic, audio, localization, and save management.
- **lwjgl3** — desktop launcher and platform-specific configuration.
- **assets** — game maps, sprites, animations, fonts, and audio resources.

The game logic is organized around separate model, controller, and view responsibilities. For example, the gameplay controller coordinates player movement, combat, enemies, boss behaviour, world interactions, and progression, while the game screen handles rendering and the HUD.

## Getting Started

### Prerequisites

- JDK 26
- Git

The repository includes the Gradle wrapper; you do not need to install Gradle separately.

### Clone the repository

```bash
git clone https://github.com/itzzkiana27/hollow-knight-assignment.git
cd hollow-knight-assignment
```

### Run the game

On macOS and Linux:

```bash
./gradlew lwjgl3:run
```

On Windows:

```bat
gradlew.bat lwjgl3:run
```

The desktop launcher starts the game in fullscreen mode. Gradle downloads the required dependencies during the first build.

### Build the project

Compile and build all modules:

```bash
./gradlew build
```

Build the desktop JAR:

```bash
./gradlew lwjgl3:jar
```

The generated JAR is placed in `lwjgl3/build/libs/`.

## Academic Context

Developed as an individual project for the **Advanced Programming** coursework at **Sharif University of Technology**.

## Disclaimer

This is an independent, non-commercial educational project inspired by Hollow Knight. It is not affiliated with, endorsed by, or sponsored by Team Cherry. Hollow Knight and its original characters, names, artwork, music, and other intellectual property belong to their respective owners.
