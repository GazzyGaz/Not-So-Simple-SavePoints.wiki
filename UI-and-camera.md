# UI and camera

## Native menu, custom side panels

The main page uses four native menu-button registrations: Warp to player, Choose level, Current saves and Preferences. The side panels are drawn with HUD primitives alongside the native pause panel. They do not replace CoopDX's pause system or global theme.

menuPages owns the selected panel and level page index. playerTravel owns the separate player picker. A selection queues its operation; the update path waits for the pause UI to close before executing it. A Back button closes the panel with the native closing sound.

Sources: [main menu registrations](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2520-L2527), [picker](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2970-L3055), [side panels](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3058-L3191).

## Rendering shared save rows

The /saves overlay and Current saves panel reuse savesHud drawing and cached row text. A save supplies destination metadata and creation time; empty slots render red. The title uses the game's menu font with alternating colours. Panels use a black fill with alpha 153 out of 255, approximately 60% opacity.

/saves is a display-only overlay. The panel adds click handling without giving the overlay its own input path. Its selection is handed to queuedLoadSlot after the native menu closes, preserving the same loader used by D-pad input.

Sources: [HUD](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2532-L2683), [clickable save rows](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3104-L3118), [queue handoff](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3179-L3190).

## Mouse input and page arrows

HUD coordinates and DJUI mouse coordinates use different resolutions. The code converts both viewport dimensions before testing hitboxes. It tracks a rising edge from the live left-button state because native pressed flags may be consumed between draws. Opening starts with the mouse considered held, so the opening click does not also select a row.

The shared navigator tests distinct left/right arrow bounds. The page counter is not a button. Level pages have seven rows; player pages have eight. Index arithmetic and wrapping must stay aligned with the displayed rows.

Controller/keyboard navigation remains with the native pause menu in this version; do not describe the custom panels as Up/Down-selectable.

Sources: [navigator](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2661-L2683), [picker input](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2990-L3034), [panel input](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L3081-L3102).

## Checkpoint cameras

captureCameraView stores the rendered view, focus and smoothing state. restoreCameraView reapplies the saved view rather than interpolating from the old level or height. A short late-play-mode pass reasserts it while native water/warp initialization finishes, then relinquishes control.

Camera preferences themselves are not copied: Free Camera and Analog Camera settings remain the player's choice. Water-to-land loading uses the game's water-exit transition to clear the submerged camera. Shell restoration adds a soft reset before saved-view restoration to clear residual wobble/quicksand state.

Sources: [camera capture/restore and staging](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1526-L1602), [apply](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1696-L1843), [late camera pass](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2354-L2372), [shell camera recovery](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L1426-L1458).

## Player-visit cameras are different

A visit is not a load of the other player's camera. It restores the captured location/movement, resets temporary camera modes and allows the destination's native camera logic to establish a local view. Brief settling avoids interpolation from the old area. This distinction matters especially for boss arenas, water and non-free camera modes.

See [visit arrival and camera](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2809-L2950) and [[Multiplayer and player travel]].

## Safe extension points

Add a standard destination through LEVEL_MENU; keep its destination ID separate from its display name. Reuse the HUD title/navigator helpers for visual consistency. Keep menu selection separate from executing a warp. Do not patch another mod's pause controls or assume exclusive ownership of HUD resolution/font state.

Source: [level menu and routing](https://github.com/GazzyGaz/Simple-SavePoints/blob/087780b3ba5fc8a1fc37799d99adbd1f6580befd/main.lua#L2434-L2477).
