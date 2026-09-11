# Getting started

## Install v1.57

1. Download **Simple-SavePoints-v1.57.zip** from the [release page](https://github.com/GazzyGaz/Simple-SavePoints/releases/tag/v1.57).
2. Extract it into your game's mods directory. The resulting file must be **mods/Simple SavePoints v1.57/main.lua**.
3. Enable Simple SavePoints in the game's Lua mod list. Enable **only one version** at a time.
4. Use the same mod version across the session when testing multiplayer behaviour.

Do not install your personal checkpoint archives into the public repository. They belong in your game's savepath.

## Save and load

| Direction | Save | Load |
| --- | --- | --- |
| Up | D-pad Up | Hold L Trigger + press Up |
| Left | D-pad Left | Hold L Trigger + press Left |
| Down | D-pad Down | Hold L Trigger + press Down |
| Right | D-pad Right | Hold L Trigger + press Right |

Press the direction freshly; holding it down is not a repeated-save command. Saving replaces only that direction's checkpoint. Bind these game controls to keys if you play on a keyboard—the mod follows the game's bindings.

Type **/saves** to toggle the current-saves overlay. It lists four slots with their destinations and creation times. Empty slots are red. A save without an older recorded timestamp shows “Date unavailable” until saved again.

The HUD display order is Up, Down, Left, Right. The internal storage/input order is Up, Left, Down, Right; these are deliberately separate.

## Menu

Open **Pause → Mod Menu → Simple SavePoints v1.57**. The native page has four buttons:

- **Warp to player...** opens the connected-player list. Select someone and close the pause menu to travel.
- **Choose level** opens seven destinations per page. Select a level and close the pause menu. Standard courses use the act-selection screen; destinations without acts enter directly.
- **Current saves** shows clickable save entries. Select a slot and close the pause menu to load it.
- **Preferences** contains Full HP on load, Restore saved coins and the host's Save/load only mode.

Each side panel has a Back button. These custom panels are **mouse-operated** in v1.57; they do not support controller Up/Down selection. Escape remains controlled by the native pause menu. The /saves overlay itself is not clickable.

## Preferences

| Setting | Who it affects | Default |
| --- | --- | --- |
| Full HP on load: /fullhp or /fh | This player | Off: restore saved health |
| Restore saved coins: /keepcoin or /kc | This player | On |
| Save/load only mode | Everyone using the compatible mod; host changes it | Off |

Preferences last for the session. Save/load only mode blocks the mod's level/player travel, not checkpoints. It is a cooperative setting, not an anti-cheat system.

## What returns, and what stays live?

Supported saves include flight, swimming, a stable death bubble, held objects and shell riding. Ordinary movement may use a safe neutral action rather than replaying the exact animation frame. Stars, door unlocks and overall game completion are not rolled back. Private slide timers can be restored; Koopa's shared race continues. Shared or changed Bowser fights have additional restrictions: see [[Objects and Bowser arenas]].

## Persistence and upgrades

Slots are stored locally through ModFS and read when the mod starts. Loading uses memory. The **mod folder name is part of the storage identity**.

To retain v1.56 saves, close the game and copy **sav/Simple SavePoints v1.56.modfs** to **sav/Simple SavePoints v1.57.modfs** in your savepath, only if the latter does not exist. Keep the original as a backup.

Two game instances using the same savepath and mod folder share the same on-disk slots—even with different player names or configuration profiles. Use separate savepaths for independent local-instance saves.

Sources: [slot bindings](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L119-L132), [storage](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L245-L318), [native buttons](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2520-L2527), [side panels](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3065-L3191).
