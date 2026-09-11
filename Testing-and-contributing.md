# Testing and contributing

## What is verified?

The v1.57 publication used the installed main.lua without gameplay changes. Publication checks established file equality and the release ZIP's contents/checksum. They were **not gameplay tests**.

The latest shell/penguin changes were syntax-checked and compared with engine behaviour, but still need manual gameplay testing. Earlier tests do not prove every current combination of players, levels, camera modes and object states works. Documentation should distinguish:

- **Implemented:** a path exists in source.
- **Statically checked:** syntax or code review covered it.
- **Gameplay verified:** a recorded reproduction was actually run.

## Regression matrix

| System | High-value cases | Observe |
| --- | --- | --- |
| Slots/persistence | Each direction; restart; overwrite one slot; separate savepaths | Correct slot, timestamp and no cross-instance confusion |
| Travel | Same area; WDW tunnel both ways; internal area from another level; rapid alternation | No entrance fall, doubled setup, stale queue or permanent timeout |
| Camera | High/low; water/land; free/analog/default; shell over quicksand | Immediate useful view, no lingering wobble or clipping pan |
| Movement | Active flight, ordinary air, swimming, stable death bubble | Correct action, orientation and controls |
| Shells | Lava, sand, slope; cross-level first load; repeat load; observer joins | Ride retained, rider protected during setup, peers see one shell |
| Penguins | Both CCM babies; restart; other player holding bird; repeated drops/loads | Correct bird, no theft, invisible duplicate or delete-on-cleanup |
| PSS | Two runners; finish-zone save; one starts while another loads; under-21 finish | Independent local HUD and correct reward behaviour |
| Koopa | Shared race active/ended/restarted; leave/rejoin | Race remains live rather than being privately rewound |
| Bowser | Solo/shared; tail spin/release; B2 tilt; changed mines/health; B3 missing floor | No duplicate boss, safe placement, live shared progress |
| Menus | Arrow wrapping; UI scales; Back; close after selecting; host restriction | One selection per click and no unintended travel |
| Player visits | Host→client and client→host; different levels; flight/swim/climb; target unavailable | Snapshot-based arrival and clean failure without stolen objects |

Start with only Simple SavePoints enabled. Then repeat relevant cases with the intended companion mods. For multiplayer, test from both host and client perspectives and record what a third observer sees. Use genuinely separate savepaths for local multi-instance tests.

## Reporting a problem

Use the [error-reporting checklist](https://github.com/GazzyGaz/Simple-SavePoints/blob/v1.57/ERROR_REPORTING_CHECKLIST.md) and [open an issue](https://github.com/GazzyGaz/Simple-SavePoints/issues).

Include mod/engine versions, player count, enabled mods, host/client role, level/area/act, slot, saved action and exact steps. State whether the load crossed an area/level or followed a restart, and whether other players saw the same issue. Attach the actual script error/log excerpt when possible. Never upload ROMs, passwords or unrelated personal information.

## Where to begin a code change

| Change | Start here | Preserve |
| --- | --- | --- |
| New stored field | CHECKPOINT_FIELDS and pack/unpack | Existing ordered layouts and defaults |
| New carried behaviour | captureInteraction and interaction dispatch | Identity, native sync lifecycle and cleanup ownership |
| New travel movement | snapshot, validation, arrival | Validated numbers, local support lookup and bounded failure |
| Menu appearance | savesHud / menuPages / drawPicker | Native pause ownership and input coordinate conversion |
| Camera fix | capture/restore and late passes | Player camera preferences and normal control after settling |
| Shared arena support | bossArena | Other players' progress and missing-floor safety |

Use the source map in [[Architecture]] for pinned references.

## Contracts contributors must not casually rename

- ModFS folder identity and the four checkpoint filenames.
- Ordered schema and supported format versions.
- Object fields oSimpleSavePointsSerial and oSimpleSavePointsSource.
- Byte packet 91 and spVisit 3/4 message contracts.
- Sync fields spSaveLoadOnly and spVisitGrace.
- Chat commands and native menu registrations.
- Local index 0 versus network global IDs.

There is no exported public Lua module API in this version. The absence of exported functions does not make packets, hooks, storage or custom object fields safe to rename. Namespace collisions with companion mods still deserve review.

## Keep changes focused

Do not replace bounded setup with permanent per-frame forcing, reuse arbitrary stale object pointers, or restart successful level initialization as a retry. Preserve host/client execution ownership. Test release, throw and dismount after restoration—not only the initial pose. Keep fixes separate from refactors where possible so regressions can be traced.

This wiki does not claim that a 16-player stress test has passed or that latency is impossible. Record measured frame times, stalls and network behaviour for any performance claim.
