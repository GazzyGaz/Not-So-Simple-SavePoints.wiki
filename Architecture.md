# Architecture

## One file, several responsibilities

The mod is loaded as a single **main.lua**. It uses local functions and local state rather than exporting a public Lua module. UI and player-travel sections use their own function scopes to avoid Lua's local-variable limit, not to introduce separate services.


Default initialization runs before gameplay callbacks: state defaults are created, object identity fields are registered, the checkpoint schema is assembled, and persistent slots are decoded. Hook registration then connects the implementation to CoopDX.


A simplified map:

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false, "padding": 24, "nodeSpacing": 35, "rankSpacing": 45}}}%%
flowchart TD
  Input["Save or load input"] --> Loader["Checkpoint logic"]
  Loader --> Storage["Slots and ModFS"]
  Loader --> Arrival["Level arrival"]
  Arrival --> Apply["Restore player"]
  Apply --> Camera["Camera and timer"]
  Apply --> Objects["Items and shells"]
  Apply --> Boss["Arena safety"]
  Updates["Engine updates"] --> Arrival
  Updates --> Camera
  Updates --> Objects
  Updates --> Boss
  UI["HUD and menus"] --> Input
  Travel["Player visit"] --> Visit["Visit arrival"]
```

## Source map

| Section | Responsibility | Source |
| --- | --- | --- |
| Runtime state | Preferences, loading phases, queues, object tracking | [state](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L12-L132) |
| Persistence | Ordered schema, encoding, decoding, startup reads | [save files](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L135-L318) |
| Identity and capture | Area identity, object keys, motion/object snapshots, pickup history | [capture](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L321-L696) |
| Interactions | Cleanup, shell visibility packets, object restoration | [objects](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L698-L954) |
| Boss arenas | Shared-fight checks, support transforms, native Bowser lifecycle | [Bowser](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L955-L1414) |
| Checkpoint execution | Camera/timers, apply, save, warp requests, load | [save/load](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1495-L2078) |
| Delayed work | Bounded restoration, queues, timeouts, late camera passes | [updates](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2080-L2372) |
| UI and travel | HUD, player visits and custom side panels | [UI/travel](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2532-L3191) |

## State ownership

| State | Owner | Lifetime |
| --- | --- | --- |
| localCheckpoints | This game instance | Decoded at startup, replaced by saves |
| localCheckpoint / activeSlot | Current local load | Points at selected slot |
| loadMode / timer / loadSettle | Local arrival controller | Pending load only |
| queuedLoadSlot | Local input queue | Latest request until safe to execute |
| raceTimer* | This player's private timer | Current applicable area/run |
| restoredObject* | Local restoration tracking | While a restored interaction exists |
| bossArena | Local arena assessment | Capture/restore decisions over shared native objects |
| savesHud / menuPages | Local interface | Session and open-panel state |
| playerTravel | Local visit controller | Request, reply and arrival |
| spSaveLoadOnly | Host-written sync-table field | Shared session preference |
| spVisitGrace | Each client's sync-table field | Brief collision grace after visiting |

**Local player index 0 means this client, not the host.** Never convert an index-0 guard into a host-only guard without understanding the consequences.

## Entry points and timing

- **HOOK_MARIO_UPDATE → marioUpdate:** reads local D-pad edges and routes save/load requests.
- **HOOK_BEFORE_MARIO_UPDATE → beforeMario:** completes destination restoration before normal movement and supplies private PSS timing before native finish checks.
- **HOOK_UPDATE → update:** advances delayed work, pickup visibility checks, pending timeouts and queued travel.
- **HOOK_ON_PLAY_MODE_UPDATE → latePlayModeRestore:** reasserts camera/timer state after normal processing.
- Interaction, physics, instant-warp, transition, act-selection and packet hooks handle their specific engine boundaries.
- UI/player-travel scopes register additional hooks later in the file. The central hook block is **not the entire registration list**.

Sources: [main registrations](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2504-L2527), [player-travel hooks](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2952-L3055), [menu hooks](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3181-L3190).

## Why not reduce everything to one restore function?

A player snapshot, a synchronized boss, a local item replacement and a camera update have different ownership and initialization rules. Sharing field-copy logic is useful; merging their lifecycles can create duplicate objects, steal another player's interaction or let entry physics overwrite the restored state. See [[Checkpoint lifecycle]] and [[Multiplayer and player travel]].
