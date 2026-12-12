# Backlog

This window lets you review what ghosts have said, as well as the choices you selected and the text you entered.<br>
If you missed something a ghost said, you can check the past conversation here.

The menu item is called “Backlog/Speech history.” This page refers to it as “Backlog.”

![Diagram of the Backlog window layout](../assets/screenshots/functions/backlog/window.svg)

## How to open it

Open it using any of the following:

- “Functions”→“Backlog/Speech history” in the right-click menu
- **Ctrl+B**
- Sakura Script `\![open,backlogviewer]`

The first time you open it, the view starts at the bottom, showing the latest speech. If you close and reopen it, it returns to your previous position. If you select it while it is already open, the window comes to the front.

## Understanding the window

Older speech appears at the top, and newer speech at the bottom. Each entry consists of a face image on the left and a speech bubble on the right.

- **Face image**<br>
  This shows the character's face as it appeared when they spoke. If there is no face image, only a thin gray frame appears.<br>
  The face is preserved as it appeared when the character spoke. Immediately after changing Dressup, the face in only the most recent entry may be redrawn with the new appearance.
- **Speech bubble**<br>
  This contains the text that was spoken. The frame color tells you who spoke.

  | Frame color | Speaker |
  |---|---|
  | Red | Main character (`\0`) |
  | Blue | Sub-character (`\1`) |
  | Green | Characters `\2` and above |
  | Gray | Choices you selected or text you entered |

  Frame colors are automatically adjusted to match the background brightness. A ghost can change these colors by specifying values such as `sakura.icon.frame.color.r` in `descript.txt` (there are also `kero.` and `char*.` variants).
- **Status bar**<br>
  The date and time of the latest speech appear at the bottom of the window in the format `Update : 年-月-日 時:分:秒`. When Backlog is integrated into [Window mode](windowmode.md), the status bar does not appear.

### Grouping speech bubbles

- Consecutive speech by the same character is grouped into one bubble. A new bubble is created when the speaker or surface changes.
- When multiple characters speak simultaneously using `\_s`, their speech appears in one bubble, and their face images are combined side by side into one image. The frame uses the first character's color.
- Each time a script finishes executing, a conversation boundary is created. The corners of bubbles facing the boundary are cut diagonally: the top two corners of the first bubble and the bottom two corners of the last bubble.

## What is recorded

### Recorded

- Normal text displayed in a balloon. Sakura Script tags in the text are removed. Text is recorded regardless of whether Voice synthesis is on or off, or whether it appeared instantly without waits.
- The text of a choice or anchor you selected. It appears in a gray bubble.
- Text confirmed in an input box. It is not recorded if you cancel.

### Not recorded

- Text displayed as choices or anchors.
- Scripts that begin and end entirely within a quick section enclosed by `\_q`. This prevents the history from filling up with displays from ghosts that use balloons like tooltips.
- Sections where Voice synthesis has been disabled with `\__v[disable]`.
- History after a ghost is closed. It is not saved to a file, so the history starts empty the next time the ghost starts.

For sections where a reading is specified with `\__v[alternate,文字列]`, the specified string is recorded instead of the text displayed in the balloon. Characters displayed in a symbol font are recorded as “X”.

Records are kept separately for each ghost. Recording starts when the ghost starts, even if the window is not open. Up to 100 bubbles are kept; when that limit is exceeded, the oldest are removed first.

## Controls

- **Scroll**<br>
  Use the mouse wheel or the scroll bar on the right. While you are viewing the bottom, the view automatically follows new speech. If you have scrolled back, the view stays where it is.
- **Close**<br>
  Closing with the “×” in the title bar only hides the window; recording continues. When you reopen it, it appears in its previous position and size (minimum 320×240).<br>
  If you close the ghost while the window is open, it opens automatically the next time you start that ghost. If you close it with “×”, it will not open automatically.
- **Taskbar**<br>
  While open as a normal window, the ghost's name appears in the window title, and the window also appears on the taskbar.

## Using it in Window mode

In [Window mode](windowmode.md), when “Also integrate Backlog/Speech history” is on in the control menu (the default), Backlog fits inside the same window as the ghost. No separate window appears on the desktop, so it can be included in captures as is. When this option is off, it appears as a separate window on the desktop.

While integrated, it behaves as follows:

- **Appearance**<br>
  It appears as a borderless panel without a title bar or status bar. Inside the window, it is always placed behind the ghost.<br>
  The base color changes to match the window background setting. If the background is white, gray, or black, it uses that color; for “Desktop,” it uses the desktop background color (the color visible around the wallpaper). For an image, it uses the specified base color or the most common color in the image (the dominant color). The text color depends on the brightness of the base color.<br>
  The size of the text, margins, and face images changes to match the ghost's balloon scale. This prevents the same speech from appearing at a different size than in the balloon.
- **Moving and resizing**<br>
  Drag the edge of the panel to resize it. Drag an empty area away from the edge to move it. When brought close to the edge of the window, it snaps into place (hold Ctrl to disable snapping).<br>
  When you move the cursor over it, a thin outline appears around the edge, and an “×” button appears in the upper right.
- **Switching integration**<br>
  When you switch the setting, Backlog stays in the same visible position. Its position and size are saved both when integration is enabled and when it is disabled.
- **Screenshot**<br>
  The Window mode “Screenshot...” command also captures the integrated Backlog. If you select a transparent background format such as “PNG transparent,” only drawn elements such as speech bubbles remain.
