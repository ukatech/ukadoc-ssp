# Window mode

This mode displays ghosts inside a single window instead of placing them directly on the desktop.<br>
The window acts like a small desktop of its own, and the ghosts stay inside it.

This is useful when you want to capture the window with streaming software while using the desktop for other work.<br>
It prevents ghosts from appearing in front of other applications or affecting the entire desktop.

![Diagram of the Window mode layout](../assets/screenshots/functions/windowmode/window.svg)

!!! tip "ヒント"

    Window mode is an experimental feature. Its usability and specifications may change in the future.

!!! tip "ヒント"

    Due to limitations of the OS, this feature is not available on Windows 7 or earlier. Use Windows 8 or later.

## Two display options

- **All ghosts in one window**<br>
  Displays all running ghosts together in a single window (the default).<br>
  It works much like a scaled-down desktop.
- **One window per ghost**<br>
  Creates a separate window for each ghost.<br>
  You can arrange ghosts in different places or capture just one of them.

## Enabling Window mode

You can switch modes using any of the following methods. They all change the same setting and always stay in sync.

- **[Right-click menu](../howto/rclick.md) → “Options”**<br>
  Choose from “Window mode - Off”, “Window mode - All ghosts”, and “Window mode - Each ghost”. The current mode is checked.<br>
  ⇒ See also the [Options menu](../config/index.md) page.
- **“[Streaming](../config/streamingtool.md)” in Preferences**<br>
  Turn on “Display ghosts in a single window” and choose either “All ghosts in one window” or “One window per ghost”.
- **The window’s “Operations” menu**<br>
  You can also switch between the same three options from the Window mode window itself. Select “Off” to return to the normal desktop display.

Your selection is saved and restored the next time you start SSP.<br>
You can also start SSP with the `--windowmode` startup option. ⇒ See the [Startup options list](option.md) page.

When you switch modes, ghosts receive `OnWindowModeChange`. You can also check the current mode using the `baseware.windowmode` property (one of `normal`, `shared`, or `perghost`).

!!! tip "ヒント"

    You cannot switch modes while a ghost is loading. In this case, the menu and checkmarks revert to their previous state, so try again after loading finishes.<br>
    When you switch modes, ghosts retain approximately the same relative positions within the screen. They will not jump to unexpected locations even if the available display area changes.

## Window appearance and size

- **Initial size and position**<br>
  When first opened, the window appears in the center of the screen at about two-thirds the size of the main monitor’s work area. In “One window per ghost” mode, windows are offset slightly so their top-left corners do not overlap.<br>
  The position and size are saved and restored the next time the window opens. In “One window per ghost” mode, they are saved separately for each ghost.
- **Title**<br>
  In “All ghosts in one window” mode, the title is “SSP/version @ Windows version”. In “One window per ghost” mode, it is the ghost’s name.
- **Resizing**<br>
  Drag the edge of the window to resize it. While dragging, the size of the area inside the window is displayed beside the cursor as “width x height”. This area is the screen as far as the ghosts are concerned.<br>
  When you resize the window, ghost positions are adjusted to fit the new area, and they receive `OnDisplayChange`. Moving the window to a monitor with a different DPI does not automatically change its size.

## Opening the “Operations” menu

All operations for the window itself are grouped in the “Operations” menu. You can open it in any of the following ways.

- **Right-click inside the window**<br>
  Right-click an area without a ghost or balloon. This works whether or not the window frame is visible.
- **Title bar menu**<br>
  If the window frame is visible, right-click the title bar (or click the icon in the top-left corner) and select “Operations” from the menu.
- **The `≡` button in the top-left corner**<br>
  When the window frame is hidden or Full screen is active, a `≡` button appears in the top-left corner when you move the mouse over the window. Click it to open the “Operations” menu.<br>
  An `×` button also appears in the top-right corner, allowing you to close the window.

## “Operations” menu items

- **Window mode - Off / All ghosts / Each ghost**<br>
  Switches the display mode (described above).
- **Full screen\[F11\]**<br>
  Expands the window to fill the monitor and hides the frame, leaving only the ghosts on screen.<br>
  Press ESC or F11 again to restore the original size. You cannot move the window or select “Show window frame” while in Full screen. The position and size from before entering Full screen are saved, so even if you exit SSP while in Full screen, the window opens at its original position and size next time.
- **Show window frame**<br>
  Toggles the title bar and frame (shown by default).<br>
  Hiding the frame gives the window a cleaner look and keeps the frame out of captures. You can still resize the window by dragging its edges. Drag near a corner to resize diagonally.<br>
  When you move the mouse over an edge, a thin line indicates where you can drag. You can also move the window by dragging an empty area inside it.
- **Integrate Backlog/speech history too**<br>
  Brings the Backlog (speech history) window inside this window as well (on by default). ⇒ See [Integrating the Backlog](#バックログの統合) below.
- **Background - White / Gray / Black / Desktop / Image...**<br>
  Changes the window background (the default is “Desktop”).<br>
  “Desktop” reproduces your current desktop wallpaper and its display style (centered, tiled, fit to screen, etc.). It updates when you change your wallpaper.<br>
  White, gray, and black are solid colors. Use them when you want to remove the background in a stream or check how a ghost looks.<br>
  Select “Image...” to open a file selection dialog and choose an image as the background. The image is enlarged to fill the window while preserving its aspect ratio, and any excess is cropped. If the selected image cannot be loaded, the background is filled with gray.
- **Screenshot...**<br>
  Saves the contents of the window as an image file. You can choose from the following 4 formats in the save dialog.<br>
  **PNG** … Saves what you see, including the background.<br>
  **PNG transparent** … Saves only the ghosts and balloons with a transparent background.<br>
  **WebP lossless** … Saves the same content as PNG using lossless WebP compression.<br>
  **WebP lossless transparent** … The WebP version with a transparent background.<br>
  A filename in the form `ssp_日付_時刻` is provided by default. Buttons and edge lines that appear on mouseover are not captured.<br>
  The image is created by combining the ghosts, balloons, and integrated Backlog, so other windows overlapping it are not captured. This option is unavailable while the window is minimized.
- **Close\[Ctrl+W\]**<br>
  Closes the window. In “All ghosts in one window” mode, SSP exits. In “One window per ghost” mode, the ghost in that window exits.<br>
  The “×” in the title bar and the `×` in the top-right corner when the frame is hidden do the same thing.

!!! tip "ヒント"

    Appearance settings such as the frame, background, and Full screen are saved separately for each window. In “One window per ghost” mode, you can even give each ghost a different background.

!!! tip "ヒント"

    **For use with a hologram device**, the recommended settings are “Background - Black”, “Show window frame” off, and “Integrate Backlog/speech history too” on.<br>
    A hologram device is a display that projects characters so they appear to float in midair. Many such devices display a computer screen, and black areas do not light up, appearing transparent instead.<br>
    Setting the background to black and preventing frames or separate windows from appearing makes it look as if only the ghosts and balloons are floating in midair.<br>
    To display them as large as the device allows, you can also use Full screen (F11).

## Changing the background from a ghost

In Window mode, the Sakura Script command `\![set,wallpaper]` and wallpaper changes made by dragging and dropping an image file change the background of this window instead of the OS wallpaper. When “All ghosts together in one window” is selected, this changes the background for all ghosts.<br>
`\![save,wallpaper]` and `\![restore,wallpaper]` also save and restore the Window mode background separately. It is kept separate from the background saved in normal mode.

When the background changes, ghosts receive `OnDesktopWallpaperChange`. In Window mode, the wallpaper as seen by ghosts is the background of this window.

!!! tip "ヒント"

    “Sitting” (`\![set,alignmenttodesktop,osuwari,…]`) is paused during Window mode and resumes when you return to normal mode.

## Integrating the Backlog

When “Also integrate Backlog / speech history” is ON, the Backlog window stays inside this window. It can be included in a capture without a separate window appearing on the desktop.<br>
Unlike the other settings, this setting applies to SSP as a whole rather than to each window, and is retained when you switch display modes. When it is OFF, the Backlog opens as a separate window on the desktop as usual.

For details on how the integrated Backlog looks and works, see the [Backlog](backlog.md#ウインドウモードで使う) page.

## Taskbar and minimizing

In Window mode, only this window appears on the taskbar. Ghosts and balloons do not appear separately.<br>
When you minimize the window, the ghosts are hidden with it, and they return when you restore it. Conversely, if you minimize all ghosts, the entire window is minimized.

## Keyboard shortcuts

The following keys are available when the window is in the foreground.

| Key | Function |
|---|---|
| F11 | Toggle Full screen |
| ESC | Exit Full screen (only while in Full screen) |

F11 and ESC work only when the window or a ghost inside it has keyboard focus. They do not work when another window, such as a settings dialog, is in the foreground.<br>
When the window itself has keyboard focus, keystrokes are passed to the ghost.
