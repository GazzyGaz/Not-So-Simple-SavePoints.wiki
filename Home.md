![Not So Simple SavePoints](https://github.com/GazzyGaz/Not-So-Simple-SavePoints/blob/main/Not-So-Simple-SavePoints.jpg)

# Not So Simple SavePoints documentation

Not So Simple SavePoints gives each player four persistent places to return to in SM64 Co-op Deluxe. A checkpoint can restore position, camera, inventory and supported movement or object interactions. It is **not an emulator savestate**: loading a checkpoint must coexist with a live multiplayer game.

This wiki is a source-linked guide to **v1.57**, written for players and developers who are new to the mod. Architecture explanations and diagrams describe the implementation, not a guarantee that every gameplay scenario has been tested.

[Download v1.57](https://github.com/GazzyGaz/Simple-SavePoints/releases/tag/v1.57) · [Source repository](https://github.com/GazzyGaz/Simple-SavePoints) · [Report an issue](https://github.com/GazzyGaz/Simple-SavePoints/issues)

## Start here

| Page | What you will learn |
| --- | --- |
| [[Player guide]] | Installation, controls, menus, upgrades and everyday use |
| [[Architecture]] | How the single Lua file is organized, where execution starts and who owns state |
| [[Checkpoint lifecycle]] | How a save becomes a file and how a load crosses levels safely |
| [[Multiplayer and player travel]] | Local versus shared state, packets, timers and visiting another player |
| [[Objects and Bowser arenas]] | Why shells, penguins and boss fights need separate restoration paths |
| [[UI and camera]] | Menu routing, HUD rendering, input handling and camera recovery |
| [[Testing and contributing]] | Known limits, regression scenarios and safe extension points |

## The central rule

**Return this player to their checkpoint without blindly resetting everyone else's game.** Local inventory and private slide timing can be restored. Koopa the Quick's shared race continues. A shared Bowser arena is not privately rewound, and a penguin held by someone else is not taken from them.


Actions such as player visits and shell visibility do use network messages; “local checkpoints” does not mean “the mod never uses networking.” See [[Multiplayer and player travel]].

## Reading the source

All runtime implementation is in [main.lua](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1-L3191). Source links in this wiki are pinned to the published v1.57 commit, so later edits will not silently move the referenced code. The repository README is the longer feature reference.

The latest v1.57 shell/penguin corrections were syntax-checked and reviewed against engine source, but **not gameplay-tested**. Broader multiplayer regression testing remains necessary. See [[Testing and contributing]] before treating a documented path as proven under all conditions.

Created by **Toxikskull & GazzyGaz**. The repository includes the GPL-3.0 license selected for this release.
