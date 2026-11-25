## Overview

Astro Duel 2 uses map files created in the open source tilemap editor Tiled, using the TMX filetype.

Tiled can be downloaded from [itch.io](https://thorbjorn.itch.io/tiled) or [GitHub Releases](https://github.com/mapeditor/tiled/releases). Documentation can be found on the official [Tiled Documentation](https://doc.mapeditor.org/en/latest/) site.

Astro Duel 2 maps were created using Tiled versions `1.2.4` and `1.9.2`, but Tiled versions up to `1.12.2` have been verified to work.

## Maps

To find your Astro Duel 2 install directory, right click the game in steam, and select "Manage/Browse local files".

Maps are found in the resources folder, `res` under the game's install directory. You can find maps under the levels folder at `res/levels`. Returning maps are packed into the binary, and can not be accessed.

Maps are organized into Modes (Co-op, Versus, Warmup), and Worlds. Maps created for a specific mode are not supported when opened in another mode, and may cause a crash. Likewise Cash Grab maps cannot be opened as non-cash-grab maps, and will cause a crash.

Worlds in Astro Duel 2 interpret layers differently - it's possible to use a map created for one world in another, but the results will vary, and may crash.

### Versus

In the base game, maps are loaded for their respective world under their world folder, based on the naming convention `<world><#>`, with # starting from 1, up to a value hardcoded for each world. This is called the "Level Pool", and is what's selected from in the Versus game mode.

The Overlay mod adds support for:

1. Loading all versus maps under each world folder `res/<world>/...`.
2. Controlling the contents of the Level Pool.
3. Custom randomization logic.

Pilot Hunters / Team Annihilation: The first 12 maps in the pool will be selected from randomly.

Deathmatch: The first 20 maps loaded will be displayed in the level picker.