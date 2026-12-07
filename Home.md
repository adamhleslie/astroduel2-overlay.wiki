# Astro Duel 2 Map Creation

## Overview

Astro Duel 2 uses map files created in the open source tilemap editor Tiled, using the TMX filetype.

Tiled can be downloaded from [itch.io](https://thorbjorn.itch.io/tiled) or [GitHub Releases](https://github.com/mapeditor/tiled/releases). Documentation can be found on the official [Tiled Documentation](https://doc.mapeditor.org/en/latest/) site.

Astro Duel 2 maps were created using Tiled versions `1.2.4` and `1.9.2`, but recent versions work (`1.12.2` tested).

## Tiled Project Setup

After installing Tiled, create a project for Astro Duel 2's level folder:

1. Open Tiled
2. Press the "New Project" button, or in the menu bar select "File/New/New Project".
3. Navigate to your Astro Duel 2 install directory.
   1. To find your Astro Duel 2 install directory, right click the game in Steam, and select "Manage/Browse local files".
4. Navigate to the "res/levels" folder.
5. Change "File name" from `untitled.tiled_project` to `AstroDuel2.tiled-project`.
6. Press "Save".
7. In the menu bar select "Project/Project Properties...".
8. Set the "Compatibility Version" dropdown to `Tiled 1.9`.
9. Press "OK".

## Maps

Maps are found in the resources folder (`res` in the game's install directory) under the levels folder at `res/levels`. Legacy maps are packed into the binary, and can not be accessed.

Maps are organized into Modes (Co-op, Versus, Warmup), and Worlds. Maps created for one mode are not supported when opened in another mode, and may cause a crash. Similarly Cash-Grab maps cannot be opened as non-Cash-Grab maps, and will cause a crash.

Worlds in Astro Duel 2 interpret layers differently - it's possible to use a map created for one world in another, but the results will vary, and may crash.

### Versus

Maps are loaded for their respective world based on the naming convention `<world><#>`, with # starting from 1, up to a value hardcoded for each world. This is called the level pool. The overlay mod adds support for loading ALL maps under each world folder `res/<world>/...`, and adding them to the level pool, regardless of their naming.

#### Mode Rules

Pilot Hunters / Team Annihilation: The first 12 maps in the pool will be selected from randomly.

Deathmatch: The first 20 maps loaded will be displayed in the level picker.

### Worlds

| World                 | Folder    | Default Maps |
| --------------------- | --------- | ------------ |
| [Old Mines](https://github.com/adamhleslie/astroduel2-overlay/wiki/Old-Mines)         | mines     | 9            |
| [Frontier](https://github.com/adamhleslie/astroduel2-overlay/wiki/Frontier)           | frontier  | 8            |
| [Flare Watch](https://github.com/adamhleslie/astroduel2-overlay/wiki/Flare-Watch)     | flare     | 8            |
| [Dark Lab](https://github.com/adamhleslie/astroduel2-overlay/wiki/Dark-Lab)           | darklab   | 8            |
| [Echo City](https://github.com/adamhleslie/astroduel2-overlay/wiki/Echo-City)         | echocity  | 9            |
| [Highrise](https://github.com/adamhleslie/astroduel2-overlay/wiki/Highrise)           | highrise  | 8            |
| [Sunken Temple](https://github.com/adamhleslie/astroduel2-overlay/wiki/Sunken-Temple) | sunken    | 9            |
| [Graveyard](https://github.com/adamhleslie/astroduel2-overlay/wiki/Graveyard)         | graveyard | 8            |
| [Gas Rigs](https://github.com/adamhleslie/astroduel2-overlay/wiki/Gas-Rigs)           | gasrigs   | 8            |

### Layers

#### spawn

Contains tiles from the "spawn" tile set. This includes gameplay elements that are spawned systematically - player and item spawn points, destructible props (plants, chandeliers, etc.), teleporters, etc.

fg

detail

bg

gravity