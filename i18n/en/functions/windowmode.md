# Window mode

This mode displays ghosts inside a single window instead of placing them directly on the desktop.<br>
The window acts like a small desktop of its own, and the ghosts stay inside it.

This is useful when you want to capture the window with streaming software or use the desktop for other tasks.<br>
Ghosts will no longer appear in front of other applications or affect the entire desktop.

![Diagram of the Window mode layout](../assets/screenshots/functions/windowmode/window.svg)

!!! tip "ヒント"

    Window mode is an experimental feature. Its usability and specifications may change in the future.

!!! tip "ヒント"

    Due to OS limitations, this feature cannot be used on Windows 7 or earlier. Please use Windows 8 or later.

## Two display modes

- **All ghosts in one window**<br>
  Displays all running ghosts together in one window (the default).<br>
  It feels like using a scaled-down version of your desktop.
- **One window per ghost**<br>
  Provides a separate window for each ghost.<br>
  You can arrange ghosts in different locations or capture just one ghost.

## Enabling Window mode

You can switch modes using any of the following methods. They all change the same setting and always stay in sync.

- **[Right-click menu](../howto/rclick.md) → “Settings”**<br>
  Choose from “Window mode - Off,” “Window mode - All ghosts,” and “Window mode - Per ghost.” The current state is checked.<br>
  ⇒ See also the [Settings](../config/index.md) page.
- **“[Streaming](../config/streamingtool.md)” in Preferences**<br>
  Turn on “Display ghosts inside a window,” then choose either “All ghosts in one window” or “One window per ghost.”
- **The window's “Operations” menu**<br>
  You can also switch between the same three options from the Window mode window itself. Select “Off” to return to the normal desktop display.

Your selection is saved and restored the next time you start SSP.<br>
You can also specify it at startup with the `--windowmode` startup option. ⇒ See the [Startup options list](option.md) page.

When you switch modes, ghosts receive `OnWindowModeChange`. You can also check the current mode using the `baseware.windowmode` property (one of `normal`, `shared`, or `perghost`).

!!! tip "ヒント"

    You cannot switch modes while a ghost is loading. In this case, the menu and check marks return to their previous state, so please try again after loading finishes.<br>
    When switching modes, each ghost's position is kept at approximately the same relative position on the screen. Even if the available display area changes, ghosts will not jump to unexpected locations.

## Window appearance and size

- **Initial size and position**<br>
  The first time you open a window, it appears in the center of the screen at about two-thirds the size of the main monitor's work area. In “One window per ghost” mode, windows are offset slightly so their top-left corners do not overlap.<br>
  The position and size are saved, so the window opens in the same place next time. In “One window per ghost” mode, these are saved separately for each ghost.
- **Title**<br>
  In “All ghosts in one window” mode, the title is “SSP/version @ Windows version.” In “One window per ghost” mode, it is the ghost's name.
- **Resizing**<br>
  Drag the edge of the window to resize it. While dragging, the size of the area inside the window is shown next to the cursor as “width x height.” This area is the screen available to the ghost.<br>
  When you resize the window, ghosts are repositioned to fit the new area and receive `OnDisplayChange`. The window does not automatically resize when moved to a monitor with a different DPI.

## Opening the “Operations” menu

All actions for the window itself are grouped in the “Operations” menu. You can open it in any of the following ways.

- **Right-click inside the window**<br>
  Right-click an area without a ghost or balloon to open it. This works whether or not the window frame is visible.
- **Title bar menu**<br>
  If the window frame is visible, right-click the title bar (or click the icon in the top-left corner) and select “Operations” from the menu.
- **The `≡` button in the top-left corner**<br>
  When the window frame is hidden or Full screen is active, the `≡` button appears in the top-left corner when you move the mouse over the window. Click it to open the “Operations” menu.<br>
  A `×` button also appears in the top-right corner, allowing you to close the window.

## “Operations” menu items

- **Window mode - Off / All ghosts / Per ghost**<br>
  Switches the display mode (as described above).
- **Full screen\[F11\]**<br>
  Expands the window to fill the monitor and hides the frame, leaving only the ghosts on screen.<br>
  Press ESC or F11 again to restore the original size. While in Full screen, you cannot move the window or select “Show window frame.” The position and size from before entering Full screen are saved, so even if you exit SSP while in Full screen, the window opens at its previous position and size next time.
- **Show window frame**<br>
  Toggles the title bar and frame (shown by default).<br>
  Hiding the frame gives the window a cleaner appearance and keeps the frame out of captures. Even without a frame, you can resize the window by dragging its edges. Drag near a corner to resize diagonally.<br>
  When you move the mouse over an edge, a thin line shows where you can drag. You can also move the window by dragging an empty area inside it.
- **Also integrate Backlog/speech history**<br>
  Brings the Backlog (speech history) window inside this window as well (on by default). ⇒ See [Integrating the Backlog](#バックログの統合) below.
- **Background - White / Gray / Black / Desktop / Image...**<br>
  Changes the window background (“Desktop” by default).<br>
  “Desktop” reproduces your current desktop wallpaper, including its display style (centered, tiled, fit to screen, and so on). It updates when you change your wallpaper.<br>
  White, gray, and black are solid colors. Use them when you want to remove the background from a stream or check how a ghost looks.<br>
  Select “Image...” to open a file selection dialog and choose an image for the background. The image is enlarged to fill the window while preserving its aspect ratio, and any excess is cropped. If the selected image cannot be loaded, the background is filled with gray.
- **Screenshot...**<br>
  Saves the window contents as an image file. You can choose from the following 4 formats in the save dialog.<br>
  **PNG** … Saves the view as shown, including the background.<br>
  **PNG transparent** … Saves only the ghosts and balloons with a transparent background.<br>
  **WebP lossless** … Saves the same content as PNG using WebP lossless compression.<br>
  **WebP lossless transparent** … A WebP version with a transparent background.<br>
  A filename in the form `ssp_日付_時刻` is provided automatically. Buttons and edge lines that appear when you move the mouse over the window are not captured.<br>
  The image is created by combining the ghosts, balloons, and integrated Backlog, so other windows are not captured even if they overlap it. This option is unavailable while the window is minimized.
- **Close\[Ctrl+W\]**<br>
  Closes the window. In “All ghosts in one window” mode, SSP exits. In “One window per ghost” mode, the ghost in that window exits.<br>
  The “×” in the title bar and the `×` in the top-right corner when the frame is hidden do the same thing.

!!! tip "ヒント"

    Appearance settings such as the frame, background, and Full screen are saved separately for each window. In “One window per ghost” mode, you can even give each ghost a different background.

!!! tip "ヒント"

    The recommended settings **when using a hologram device** are “Background - Black,” “Show window frame” off, and “Also integrate Backlog/speech history” on.<br>
    A hologram device is a display that projects characters so they appear to float in midair. Many display a computer screen, and on such devices, black areas do not light up and appear transparent.<br>
    By setting the background to black and keeping the frame and other windows hidden, you can make it look as though only the ghosts and balloons are floating in the air.<br>
    To make the image fill the device's display area, you can also use Full screen (F11).

## Changing the background from a ghost

In Window mode, the Sakura Script `\![set,wallpaper]` and wallpaper changes made by dragging and dropping an image file change the background of this window rather than the OS wallpaper. When “All ghosts in one window” is selected, this changes the background for all ghosts.<br>
`\![save,wallpaper]` and `\![restore,wallpaper]` also save and restore the Window mode background separately. It is kept separate from the background saved in normal mode.

When the background changes, the ghost receives `OnDesktopWallpaperChange`. In Window mode, the wallpaper as seen by the ghost is the background of this window.

!!! tip "ヒント"

    “Sitting” (`\![set,alignmenttodesktop,osuwari,…]`) is paused while in Window mode and resumes when you return to normal mode.

## Backlog integration

When “Also integrate Backlog/speech history” is ON, the Backlog window stays inside this window. No separate window appears on the desktop, so it can be included in a capture as is.<br>
Unlike the other settings, this setting applies to SSP as a whole rather than to each window, and remains in effect when you switch display modes. When it is OFF, the Backlog opens as a separate window on the desktop, as usual.

For the appearance and operation of the Backlog while integrated, see the [Backlog](backlog.md#ウインドウモードで使う) page.

## Taskbar and minimizing

In Window mode, only this window appears on the taskbar. Ghosts and balloons do not appear separately.<br>
When you minimize the window, the ghosts are also hidden, and they return when you restore it. Conversely, if you minimize all ghosts, the window itself is minimized.

## Keyboard shortcuts

The following keys are available when the window is in the foreground.

| Key | Function |
|---|---|
| F11 | Toggle Full screen |
| ESC | Exit Full screen (only while in Full screen) |

F11 and ESC work only when the window or a ghost inside it has keyboard focus. They do not work when another window, such as a settings dialog, is in the foreground.<br>
When the window itself has keyboard focus, key input is passed to the ghost.
