# Checkpoint lifecycle

## Saving

A D-pad save creates a fresh checkpoint table rather than mutating an older slot. The save records the current destination, player state, supported interactions, private timer, camera and pickup history. The selected in-memory slot is replaced, then serialized to ModFS. If persistence fails, the new save remains usable during the current session.

Sources: [save](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1845-L1948), [blank schema and serialization](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L232-L298).

## Storage contract

| Slot | ModFS file |
| --- | --- |
| Up | checkpoint-up.sav |
| Left | checkpoint-left.sav |
| Down | checkpoint.sav |
| Right | checkpoint-right.sav |

The binary format begins with a version byte. Ordered numeric schema fields follow as little-endian doubles. Pickup IDs follow as a count and unsigned integers. New saves use **format 4**; the decoder also accepts formats 2 and 3 using their recorded field counts and defaults for later fields.

Field order is a compatibility contract. Do not reorder CHECKPOINT_FIELDS just to group related names. Unsupported formats, decoding failures and trailing bytes are rejected; this is not a claim of exhaustive semantic validation of every numeric value.

loadPersistentSlots reads once at startup. Normal load requests do **not** read files or ask the host for checkpoint data. ModFS writes still involve local I/O when saving, so “no I/O during load” should not be confused with “saving can never take time.”

Sources: [schema](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L143-L230), [encode/decode/startup](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L245-L318).

## Loading

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false, "padding": 24, "nodeSpacing": 35, "rankSpacing": 45}}}%%
flowchart TD
  Request["Select slot"] --> Empty{"Save exists?"}
  Empty -->|No| Message["Show empty slot"]
  Empty -->|Yes| Same{"Area active?"}
  Same -->|Yes| Boss{"Boss ready?"}
  Same -->|No| Warp["Request arrival"]
  Warp --> Ready["Check destination"]
  Ready --> Boss
  Boss -->|No| Wait["Stage and wait"]
  Wait --> Ready
  Boss -->|Yes| Apply["Apply checkpoint"]
  Apply --> Settle["Brief settling"]
  Settle --> Play["Resume play"]
```

load selects the in-memory slot and supersedes an unconsumed level-menu choice. If the destination is active, it calls apply or waits for required boss data. Otherwise requestWarp starts arrival. The explicit states are **LOAD_NONE**, **LOAD_LEVEL** and **LOAD_BOWSER**.

Sources: [load and beforeMario](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1984-L2045), [load state defaults](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L24-L47).

## Crossing areas and levels

- Same-level area changes use the direct area helper and immediately stage Mario and camera.
- Cross-level changes first try the saved area's entry. If that request fails and the area is not area 1, the code tries area 1, then changes to the internal destination after initialization.
- A successful level initialization is not restarted repeatedly. Overlapping initialization is a known source of duplicated objects and broken entry actions.
- beforeMario applies the checkpoint before the destination's ordinary movement update rather than waiting for a painting-entry landing.
- The incoming star transition is suppressed only while the checkpoint path owns the relevant cross-level load.

Source: [warp, transition and arrival](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1950-L2045).

## Rapid loads and failure handling

Only the newest queued slot is retained while a load is pending. update consumes it when loading is idle and the local action permits it. Pending setup uses bounded frame counters; a location change resets the settling counter. Defaults are 180 frames for level setup and 300 for boss readiness—not universal wall-clock latency guarantees.

An unavailable entry reports “SavePoint destination is unavailable.” A pending timeout reports “SavePoint load stopped; press load again.” Investigate these as different stages rather than treating every failure as corrupt storage.

Sources: [input and action gates](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2047-L2078), [timeout and queued loads](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2293-L2340).

## Restore order matters

apply coordinates cleanup, environment/action restoration, inventory, camera, timers and interactions. Short physics/camera guards exist because native setup can continue after placement. They must end so the player regains ordinary controls. Flying and bubble snapshots need their native lifecycle; ordinary airborne saves are not equivalent to active flight.

See [apply](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1696-L1843), [[Objects and Bowser arenas]] and [[UI and camera]].
