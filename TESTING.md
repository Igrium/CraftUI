# In-game test checklist for Minecraft updates

Run this once everything compiles against a new Minecraft version. Sections are ordered so that the most
fundamental breakage shows up first. For a quick check, do sections 1-5. Do all of it before a release.

## 0. Setup

- [ ] `./gradlew build` passes, including unit tests.
- [ ] Start the test client with `./gradlew runTestmodClient`.
- [ ] Use a **singleplayer creative world with cheats**. TNT and NBT picking need the integrated server.
- [ ] Keep the log visible. Any new error or warning mentioning CraftUI, ImGui, mixins or the GPU device needs a look.

| Command | Opens |
| --- | --- |
| `/apptest open`, `/apptest close` | The test app: docked viewport, NBT editor, gizmo, render events |
| `/craftui demo` | ImGui demo inside a Minecraft screen |
| `/craftui demo open`, `/craftui demo close` | ImGui demo with no screen |

## 1. Startup and basic rendering

*Covers: mixin application, ImGui backend, scissor clamp, fonts.*

- [ ] The game reaches the title screen and loads a world without a crash or mixin error.
- [ ] With no app open, the game looks and controls normally.
- [ ] `/craftui demo open`: the window draws with correct colors, sharp text and no flicker.
- [ ] Drag the demo window partly off **each** screen edge, scroll its contents, and shrink it. No crash, no badly clipped content.
- [ ] `/craftui demo close`: the window disappears and mouse and keyboard work normally again.
- [ ] `/craftui demo`: opens as a screen with a free cursor. Escape closes it and returns to the game.

## 2. Viewport

*Covers: `MixinWindow`, `ViewportComposite`, `MixinMinecraft`.*

Run `/apptest open`.

- [ ] The world is drawn exactly inside the Viewport window: not offset, stretched, flipped, black or cropped.
- [ ] Resize the viewport by dragging the dock splitters. The world follows, with the correct aspect ratio.
- [ ] Undock the Viewport window and move it around, including partly off-screen. No crash, and the world stays aligned.
- [ ] Shrink the viewport until it is tiny. No crash.
- [ ] The HUD (hotbar, crosshair) fits the viewport and rescales with it. Try several GUI Scale values, including Auto.
- [ ] Resize the game window, toggle fullscreen (F11), then minimize and restore. Everything recovers.
- [ ] `/apptest close`: the world fills the whole window again at the correct resolution and GUI scale.
- [ ] Open and close the app several times. No leftover image, no steady FPS loss.

## 3. Mouse and keyboard

*Covers: `MixinMouseHandler`, `MixinKeyboardHandler`, `MixinGui`, `CursorLockManager`, text input.*

With the test app open:

- [ ] Type in "Type some text.": letters, Shift, Backspace, Ctrl+C / Ctrl+V. The player does not move and no Minecraft keybinds fire.
- [ ] Clicking and scrolling over a UI panel does not attack, place blocks or change hotbar slot.
- [ ] Open the inventory. Item hover and clicks line up with the cursor in all four corners of the viewport.
- [ ] Open chat, click its text field and type. Then type in the ImGui text field, then in chat again. Text always goes to only one of them.
- [ ] With chat open, "Close Chat Window" closes it.
- [ ] Hold W and, while holding it, make the cursor unlock. The player does not keep walking.
- [ ] When the cursor unlocks, it appears near the center of the viewport.

Try each **Viewport Input Mode** with no Minecraft screen open:

- [ ] `NONE`: the cursor never locks.
- [ ] `HOLD`: holding right mouse over the viewport locks the cursor and lets you look and walk. Releasing unlocks it.
- [ ] `DRAG` (default): the same, but only once the mouse starts dragging. A right-click without dragging opens the context menu.
- [ ] `FOCUS`: clicking the viewport gives control to the game. Focusing a UI window gives it back.
- [ ] `ALWAYS`: the cursor stays locked. Open chat to free it and change the mode back.

After closing the app:

- [ ] Mouse look, movement, clicking, scrolling, chat and the inventory all work normally.
- [ ] Close the app while the ImGui text field is focused. The keyboard still works in game.

## 4. Raycasting and viewport controls

*Covers: `RaycastManager`, `CameraStateImpl`, `ViewportControlHelper`, `AccessorMouseHandler`.*

- [ ] Turn on "Do Click Explosion" and left-click blocks at the **center and near every corner** of the viewport. TNT spawns under the cursor each time.
- [ ] Repeat with the viewport docked somewhere else and resized, with a different FOV, and with a different GUI Scale.
- [ ] Middle-click a mob. Its NBT loads in the NBT Editor.

Turn off "Do Click Explosion" and switch to spectator mode:

- [ ] Alt + left-drag orbits around the point under the cursor.
- [ ] Alt + middle-drag pans.
- [ ] Middle-drag zooms, and so does the scroll wheel over the viewport.
- [ ] Orbiting while pointing at the sky works, using the fallback distance.
- [ ] The camera doesn't jump when a move starts or ends.

## 5. Gizmo

*Covers: `GizmoHelper`, and the projection and view matrices.*

Click "Reset to Player" in the Gizmo window, then step back.

- [ ] The cube and gizmo stay fixed in the world while you look, walk, fly and change FOV.
- [ ] Repeat with View Bobbing on, and while sprinting.
- [ ] Translate, Rotate, Scale and Universal each work, in both Local and World mode. The values shown match.
- [ ] Snap works.
- [ ] "Summon TNT at Gizmo" spawns TNT at the gizmo's position.
- [ ] Dragging the gizmo does not also move the camera or trigger a click explosion.
- [ ] Go far from the origin (`/tp 1000000 100 1000000`) and reset the gizmo. It doesn't visibly jitter.

## 6. Textures, icons and NBT editor

- [ ] The creeper texture in "Upper Window" is crisp, the right way up and correctly colored.
- [ ] The NBT list icon and the three Font Awesome icons draw as icons, not boxes or question marks.
- [ ] In the NBT Editor, edit one value of each type. "New NBT" appears in chat with the right value.
- [ ] Add, remove, rename and reorder entries, including inside the nested compound and list.
- [ ] Copy SNBT and paste it back. Pasting invalid text shows an error, not a crash.
- [ ] With "Allow Editing NBT" off, nothing can be edited.
- [ ] "Open NBT Editor in popup" works.

## 7. File dialogs

Do this with "Prefer Native File Dialog" **on**, then again with it **off** (the ImGui dialog).

- [ ] "Open file chooser": choosing a file prints its path in chat. Cancelling prints "You didn't select a file."
- [ ] The Jpeg and PNG filters work.
- [ ] Under "Open a popup", Open File, Open Folder and Save File all work, and the popup stays usable.
- [ ] ImGui dialog only: saving over an existing file asks for confirmation.
- [ ] The log has no "Error initializing NFD. Falling back to internal."

## 8. Settings, styles and layouts

*Covers: `MixinOptionsScreen`, `CraftAppScreen`, resource reload listeners.*

- [ ] Options has a "CraftUI Settings" button that fits the layout. Check from both the title screen and the pause menu.
- [ ] The settings window opens with translated text and tooltips. Done and Escape both return to Options.
- [ ] Switching between Dark and ImGui Native applies immediately.
- [ ] Press F3+T with the test app open. Fonts, icons, style and layout survive the reload.
- [ ] In the test app, switch Layout between "Default" and "Layout 1". The windows rearrange. ("Layout 2" has no layout file, so don't treat its lack of a preset as a regression.)
- [ ] Move some windows, restart the game and reopen the app. Positions are kept, and so are the settings.
- [ ] "Reset UI Layout" restores the original layout.
- [ ] Turn on External Viewports and restart. Drag a UI window outside the game window, then move the game window. Nothing crashes, and the world viewport stays aligned. Turn it off again afterwards.

## 9. Render events

In the test app's "Render Events" window, look for red `[FAIL]` lines.

- [ ] "Documented Behavior": close and reopen the app, then check that both lines pass.
- [ ] "Frame Order": click "Capture Next Frame". Every check passes.
- [ ] "COMPUTE_VIEWPORT_BOUNDS": try "Force null" (world fills the window) and "Force inset" with different sizes. The check passes. Set it back to "Pass-through".
- [ ] "UPDATE_STYLE": override the rounding. Windows change immediately and both checks pass. Turn it off and click "Force Style Update" to restore.
- [ ] "Draw Tests": the overlay window appears, and the magenta outline matches the viewport edges exactly.

## 10. Crash handling

Do this last, since it closes the game.

- [ ] "Throw Exception" produces a normal Minecraft crash report containing "Test Exception" and naming `TestApp`. It isn't a native crash or a hang.

## 11. Before release

- [ ] If this Minecraft version offers more than one graphics backend, repeat sections 1, 2 and 6 on each.
- [ ] Repeat sections 1, 2, 3 and 7 on Windows and macOS if you can. On macOS, check a Retina display, where window size and framebuffer size differ.
- [ ] Put the **built jar** from `build/libs` in a normal Fabric install with only Fabric API. It launches, and the settings screen and file dialog work. This catches missing bundled libraries that the dev environment hides.
- [ ] Add Mod Menu. CraftUI's config button opens the settings screen.
- [ ] Check whether these workarounds are still needed:
  - `MixinImGuiImplBlaze3D`: scissor clamp, until Fabric Gui ImGui handles it.
- [ ] Compare `MixinWindow.calculateScale` and `setGuiScale` with vanilla. They are reimplemented copies, so vanilla changes won't cause a compile error.

## If something fails

| Symptom | Look at first |
| --- | --- |
| Crash at startup naming a mixin | The target method or call named in the error |
| UI never appears | `MixinMinecraft`, `AppManager.render`, Fabric Gui ImGui version |
| World black, offset or stretched in the viewport | `ViewportComposite`, `MixinWindow` |
| World stays small after closing the app | `ViewportComposite.restoreWorldTarget`, `MixinWindow` |
| Clicks land in the wrong place in menus | `MouseUtils`, `MixinMouseHandler.craftui$onCursorPos` |
| TNT or orbit point is off, menus are fine | `RaycastManager`, `CameraStateImpl`, raw vs GUI-scaled mouse coordinates |
| Gizmo drifts or swims | `CameraStateImpl`, `GizmoHelper` |
| Can't type in ImGui, or typing also moves the player | `AppManager.updateTextInput`, `MixinKeyboardHandler` |
| Cursor stuck locked or unlocked | `CursorLockManager`, `MixinGui`, `MixinMouseHandler` |
| Text or icons become boxes after F3+T | `ImFontManager`, `CraftImGuiService.reloadFontsTexture` |
