# Window mode

This mode displays ghosts inside a window instead of placing them directly on the desktop.<br>
The inside of the window behaves like a small desktop, and ghosts live only within it.

This is useful when you want to capture the window with streaming software or use the desktop for other work.<br>
Ghosts will no longer appear in front of other apps or affect the desktop as a whole.

![Diagram of the Window mode layout](../assets/screenshots/functions/windowmode/window.svg)

!!! tip "ヒント"

    Window mode is an experimental feature. Its behavior and specifications may change in the future.

!!! tip "ヒント"

    Due to OS limitations, this feature is not available on Windows 7 or earlier. Use Windows 8 or later.

## Two display modes

- **One window for all ghosts**<br>
  Displays all running ghosts together in one window (the default).<br>
  It feels like using a smaller version of your desktop.
- **One window per ghost**<br>
  Creates a separate window for each ghost.<br>
  You can arrange ghosts in different locations or capture just one ghost.

## Enabling Window mode

You can switch modes using any of the following methods. They all control the same setting and always stay in sync.

- **[Right-click menu](../howto/rclick.md) → "Settings"**<br>
  Choose from "Window mode - Off", "Window mode - All ghosts", and "Window mode - Per ghost". The current selection is checked.<br>
  ⇒ See also the [Settings](../config/index.md) page.
- **"[Streaming](../config/streamingtool.md)" in Preferences**<br>
  Turn on "Display ghosts inside a window", then choose either "One window for all ghosts" or "One window per ghost".
- **The window's "Actions" menu**<br>
  You can also switch between the same three options from the Window mode window itself. Select "Off" to return to the normal desktop display.

Your selection is saved and restored the next time you start SSP.<br>
You can also start SSP in Window mode using the `--windowmode` startup option. ⇒ See the [startup options list](option.md).

When you switch modes, ghosts receive `OnWindowModeChange`. You can also check the current mode using the `baseware.windowmode` property (one of `normal`, `shared`, or `perghost`).

!!! tip "ヒント"

    You cannot switch modes while a ghost is loading. If you try, the menu and check marks will return to their previous state. Please try again after loading finishes.<br>
    When switching modes, ghosts' positions are kept at roughly the same proportions relative to the screen. They will not jump to unexpected locations when the available display area changes.

## Window appearance and size

- **Initial size and position**<br>
  The first time a window opens, it appears in the center of the screen at about two-thirds the size of the main monitor's work area. In "One window per ghost" mode, windows are offset slightly so their top-left corners do not overlap existing windows.<br>
  The position and size are saved, and the window opens in the same place next time. In "One window per ghost" mode, these are saved separately for each ghost.
- **Title**<br>
  In "One window for all ghosts" mode, the title is "SSP/version @ Windows version". In "One window per ghost" mode, it is the ghost's name.
- **Resizing**<br>
  Drag the edge of the window to resize it. While you drag, the size of the area inside the window is shown next to the cursor as "width x height". This area is the screen size as far as ghosts are concerned.<br>
  When you resize the window, ghosts are repositioned to fit the new area and receive `OnDisplayChange`. Moving the window to a monitor with a different DPI does not automatically change its size.

## Opening the "Actions" menu

All actions for the window itself are grouped in the "Actions" menu. You can open it in any of the following ways.

- **Right-click inside the window**<br>
  Right-click an area without a ghost or balloon to open the menu. This works whether or not the window frame is visible.
- **Title bar menu**<br>
  When the window frame is visible, right-click the title bar (or click the icon in the top-left corner) to find "Actions" in the menu that appears.
- **The `≡` button in the top-left corner**<br>
  When the window frame is hidden or Full screen is active, a `≡` button appears in the top-left corner when you move the mouse over the window. Click it to open the "Actions" menu.<br>
  A `×` button also appears in the top-right corner, allowing you to close the window.

## "Actions" menu items

- **Window mode - Off / All ghosts / Per ghost**<br>
  Switches the display mode (described above).
- **Full screen\[F11\]**<br>
  Expands the window to fill the monitor and hides its frame, leaving only the ghosts on screen.<br>
  Press ESC or F11 again to restore the previous size. While in Full screen, you cannot move the window or select "Show window frame". The position and size from before entering Full screen are saved, so even if you exit SSP while in Full screen, the window opens at its previous position and size next time.
- **Show window frame**<br>
  Toggles the title bar and frame (visible by default).<br>
  Hiding the frame gives the window a cleaner appearance and keeps the frame out of captures. Even without a frame, you can resize the window by dragging its edges. Drag near a corner to resize diagonally.<br>
  When you move the mouse over an edge, a thin line indicates where you can drag. You can also move the window by dragging an empty area inside it.
- **Also integrate Backlog/speech history**<br>
  Brings the Backlog (speech history) window inside this window as well (on by default). ⇒ See [Backlog integration](#バックログの統合) below.
- **Background - White / Gray / Black / Desktop / Image...**<br>
  Changes the window background (default: "Desktop").<br>
  "Desktop" reproduces your current desktop wallpaper and its display method (centered, tiled, fit to screen, etc.). It updates when you change your wallpaper.<br>
  White, gray, and black are solid colors. Use them when you want to remove the background in a stream or check how a ghost looks.<br>
  Selecting "Image..." opens a file selection dialog where you can choose an image for the background. The image is enlarged to fill the window while preserving its aspect ratio, and any excess is cropped. If the selected image cannot be loaded, the background is filled with gray.
- **Screenshot...**<br>
  Saves the contents of the window as an image file. You can choose from the following 4 formats in the save dialog.<br>
  **PNG** … Saves what you see, including the background.<br>
  **PNG - Transparent background** … Saves only the ghosts and balloons with a transparent background.<br>
  **WebP lossless** … Saves the same content as PNG using lossless WebP compression.<br>
  **WebP lossless Transparent background** … The WebP version with a transparent background.<br>
  A filename in the form `ssp_日付_時刻` is provided in advance. The buttons and edge lines that appear on mouseover are not included.<br>
  The image is made by layering the ghosts, balloons, and integrated Backlog, so other windows overlapping it are not captured. This option is unavailable while the window is minimized.
- **Close\[Ctrl+W\]**<br>
  Closes the window. In "One window for all ghosts" mode, SSP exits. In "One window per ghost" mode, the ghost in that window exits.<br>
  The "×" in the title bar and the `×` in the top-right corner when the frame is hidden do the same thing.

!!! tip "ヒント"

    Appearance settings such as the frame, background, and Full screen are saved separately for each window. In "One window per ghost" mode, you can give each ghost a different background.

!!! tip "ヒント"

    The recommended settings **when using a hologram device** are "Background - Black", "Show window frame" off, and "Also integrate Backlog/speech history" on.<br>
    A hologram device is a display that projects characters so they appear to float in the air. Many display a computer screen, and on such devices, black areas do not light up and appear transparent.<br>
    Setting the background to black and keeping the frame and other windows out of view makes the ghosts and balloons appear to float in midair.<br>
    If you want the image to fill the device's display area, you can also use Full screen (F11).

## Changing the background from a ghost

In Window mode, changing the wallpaper with the Sakura Script command `\![set,wallpaper]` or by dragging and dropping an image file changes this window's background rather than the OS wallpaper. When "All ghosts in one window" is selected, it changes the background for all ghosts.<br>
`\![save,wallpaper]` and `\![restore,wallpaper]` also save and restore the Window mode background separately. It is kept separate from the background saved in normal mode.

When the background changes, ghosts receive `OnDesktopWallpaperChange`. In Window mode, this window's background is the wallpaper as far as ghosts are concerned.

!!! tip "ヒント"

    "Sitting" (`\![set,alignmenttodesktop,osuwari,…]`) is paused during Window mode and resumes when you return to normal mode.

## Integrating the Backlog

When "Also integrate Backlog / speech history" is ON, the Backlog window is contained within this window. Since no separate window appears on the desktop, you can include it in a capture as is.<br>
Unlike the other settings, this setting applies to SSP as a whole rather than to each window, and remains in effect when you switch display modes. When it is OFF, the Backlog opens as a separate window on the desktop, as usual.

For information on how the integrated Backlog looks and works, see the [Backlog](backlog.md#ウインドウモードで使う) page.

## Taskbar and minimizing

In Window mode, only this window appears on the taskbar. Ghosts and balloons do not appear separately.<br>
When you minimize the window, the ghosts are minimized with it, and they return when you restore it. Conversely, if you minimize all ghosts, the window itself is minimized.

## Keyboard shortcuts

The following keys are available when the window is in the foreground.

| Key | Function |
|---|---|
| F11 | Toggle Full screen |
| ESC | Exit Full screen (only while in Full screen) |

F11 and ESC work only when the window or a ghost inside it is receiving keyboard input. They do not work when another window, such as a settings dialog, is in the foreground.<br>
Keys pressed while the window itself is receiving keyboard input are passed to the ghosts.
