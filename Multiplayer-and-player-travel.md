# Multiplayer and player travel

## Local checkpoints inside a shared world

The entire checkpoint table is not synchronized. Each client owns its slots and private loading controller. Native world objects and several session systems still participate in CoopDX networking.

| Mechanism | Who performs it | What crosses the network |
| --- | --- | --- |
| Checkpoint save/load | Local player | No full checkpoint exchange |
| Save/load only mode | Host initializes and toggles | spSaveLoadOnly sync-table value |
| Shell visibility | Rider announces state; receive path handles relay/peer visuals | Byte packet 91 |
| Warp to player | Visitor requests; target snapshots itself and replies | spVisit messages 3 and 4 |
| Visit collision grace | Arriving client updates its field | spVisitGrace sync-table value |
| Native object restoration | Relevant interaction path | Native object synchronization where used |

Sources: [host preference](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L12-L21), [shell packet handling](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L708-L764), [visit request/reply](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2764-L2807), [collision grace](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2952-L2968).

## Timers are not all the same

**Princess's Secret Slide:** the mod owns a local timer override and reasserts that player's HUD value around native updates. A saved running timer resumes; a finished timer remains stopped. A fallback checks for an existing time-trial star before creating a local reward when the shared slide flag interferes.

**Koopa the Quick:** one shared race stays live. Loading changes the player's position but does not rewind Koopa, the lobby timer or the finish state. The game remains responsible for starting, continuing and resetting that race.

Sources: [timer logic](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1604-L1694), [timer updates](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2246-L2260). Treat cross-player PSS races as a high-priority regression scenario, not an unqualified guarantee.

## Visiting another player

```mermaid
sequenceDiagram
  participant V as Visitor
  participant T as Target client
  participant E as Visitor engine
  V->>V: Select player, then close pause menu
  V->>T: spVisit 3, target ID and request token
  T->>T: Check readiness and capture movement
  T-->>V: spVisit 4, ready flag and snapshot
  V->>V: Validate reply and outstanding token
  V->>E: Initialize destination if required
  E-->>V: Destination ready
  V->>V: Restore supported movement and local camera
  V->>V: End brief player-collision grace
```

The snapshot is captured **when the request reaches the target**, not at an identical wall-clock instant on both machines. It stays fixed during travel; the visitor does not chase the target's subsequent movement.

A visit does not write a save slot or restore the target's inventory, held object, ridden object, boss or platform. Flight, swimming, sliding and supported climbing/hanging receive movement-specific handling. Pole/tree references must be resolved in the visitor's local area; another process's object pointer cannot be reused.

Exact arrival can briefly overlap the target. The implementation uses temporary **player-only collision grace**, rather than a permanent offset. It does not disable terrain or enemy interactions globally.

Sources: [snapshot and reply validation](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2685-L2807), [support resolution and arrival](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2809-L2950), [collision handling](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2952-L2968).

## Unavailable targets and validation

Cutscenes, transitions, death bubbles, unsupported automatic rides, missing supports, invalid destinations, disconnects and missing replies can reject travel. The UI reports that the selected player is currently unavailable. Incoming requests are rate-limited; replies must match the outstanding target/token and pass numeric/destination checks. These are cooperative protocol safeguards, not a security boundary against a modified client.

The player list uses connected global identities, not an assumption that every client has the same local index layout. It explicitly compares the integer headless-server flag because Lua treats zero as truthy.

Sources: [protocol validation](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2775-L2807), [connected-player list](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2984-L3055).

## Shared-computer testing

Different clients on separate computers have separate local files. Two processes on one computer can share a savepath and mod folder; then they share persistent archives regardless of names/config profiles. Separate their savepaths before testing independent persistence.

Continue with [[Objects and Bowser arenas]] and [[Testing and contributing]].
