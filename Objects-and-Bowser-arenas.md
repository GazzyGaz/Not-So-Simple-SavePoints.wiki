# Objects and Bowser arenas

A held pose alone is not enough. Mario must be linked to a live object with the right action, interaction flags and ownership. This is why ordinary items, shells, penguins and Bowser cannot all use one generic spawn-and-copy routine.

## Object identity and cleanup

The mod tracks a restored object's source identity and a serial stored in custom fields **oSimpleSavePointsSerial** and **oSimpleSavePointsSource**. The engine may reuse object slots; cleanup must not delete an unrelated object just because an old reference looks familiar. Re-saving a restored item should continue to refer to its original source rather than treating each replacement as a new collectible.

Sources: [tracking state](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L65-L80), [object identity](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L407-L440), [cleanup and release](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L766-L821).

## Restoration policy

| Object type | Strategy | Why |
| --- | --- | --- |
| Ordinary supported carryable | Restore a replacement and reconnect Mario | Position alone loses the held interaction |
| Bob-omb | Include behaviour-specific timer fields | Loading should retain the saved fuse, not restart it |
| Koopa shell | Stage attachment and native ride state; provide a peer visual fallback | Destination setup or synchronization can discard the apparent ride |
| Baby penguin | Reuse matching initialized native bird | Native penguin behaviour can synchronize even a nominally non-sync spawn |
| Bowser | Reuse the native synchronized root after arena checks | Cloning a boss or child parts breaks the fight hierarchy |

Sources: [capture fields](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L457-L579), [spawn policy](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L840-L882), [interaction dispatch](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1426-L1493).

## Shells in v1.57

Cross-level loads can need several setup frames before reconnecting the shell. During that bounded stage, the local player receives physics/surface protection so lava, quicksand or a slope cannot immediately invalidate the ride. Restoration explicitly sets ride action and shell interaction type, clears stale interaction state/quicksand depth, and soft-resets then restores the camera view.

The real shell remains the gameplay object. Peers can draw a non-interactive fallback if the native synchronized shell is missing; that fallback is not a second rideable object. Shell announcements are distinct from checkpoint synchronization.

Sources: [shell attachment](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1426-L1458), [delayed shell work](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2106-L2146), [peer visuals](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2148-L2244), [hazard hook](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2511-L2513).

## Penguins in v1.57

spawnCheckpointObject checks both small-penguin behaviours and searches for an initialized, active match using object identity or home coordinates/parameters. A bird held by another player is excluded. Successful restoration uses the existing bird; cleanup must release it rather than delete it as a disposable replacement.

If it cannot be restored, a short retry window ends with **“Saved penguin unavailable or held by another player. Position loaded without it.”** Existing ambiguous duplicates from older sessions are not automatically deleted. Restart/re-enter before testing the correction.

Sources: [penguin matching](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L847-L868), [held restoration](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1460-L1480), [bounded retry](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2310-L2323).

## Bowser: preserve the whole fight's consistency

| Arena condition | Intended load policy |
| --- | --- |
| Compatible, unoccupied Bowser 1/2 fight | Restore supported boss action or tail-spin state |
| Another player present | Keep the shared boss/floor live; do not take a tail hold |
| Irreversible progress differs | Preserve live progress instead of partially rewinding the fight |
| Bowser 2 platform moved | Use platform-relative placement; tilt restore is gated by fight checks |
| Bowser 3 floor section gone | Do not rebuild it; refuse unsafe placement |

Arena capture records mine/progress indicators, platform identity and Mario's point relative to a supported platform. resolvePosition transforms that point through the current platform orientation and validates the floor. This avoids restoring stale world coordinates over lava after the platform tilts away.

Bowser's body, jaw and tail stay attached to the native hierarchy. Held restoration has grab, held and settle phases. Rendering must switch correctly between the held model and world model; release must leave native throw and return logic running.

Sources: [arena ownership and platforms](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L963-L1079), [native boss lookup/world restore](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1083-L1220), [held rendering and phases](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1222-L1414).

**Validation note:** the v1.57 shell/penguin changes have not yet been gameplay-tested. The descriptions above explain code paths, not proof that every multiplayer edge case is resolved. See [[Testing and contributing]].
