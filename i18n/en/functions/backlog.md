# Backlog

This window lets you review what the ghost said, the choices you selected, and the text you entered.<br>
If you missed something the ghost said, you can check the past conversation.

The menu item is called “Backlog/Speech history.” This page calls it the “Backlog.”

![Diagram of the Backlog window layout](../assets/screenshots/functions/backlog/window.svg)

## How to open it

Open it using any of the following:

- “Functions”→“Backlog/Speech history” in the right-click menu
- **Ctrl+B**
- The Sakura Script `\![open,backlogviewer]`

When first opened, the window shows the bottom of the history (the latest speech). If you select it while it is already open, the window comes to the front.

## Reading the window

Older speech appears at the top and newer speech at the bottom. Each entry consists of a face image on the left and a speech bubble on the right.

- **Face image**<br>
  This shows the area around the character's face when they spoke. If there is no face image, only a thin gray frame appears.<br>
  The face is preserved as it appeared when the character spoke. Immediately after changing the Dressup, the face in the latest entry alone may be redrawn with the new appearance.
- **Speech bubble**<br>
  This contains the text spoken. The frame color indicates who spoke.

  | Frame color | Speaker |
  |---|---|
  | Red tones | Main character (`\0`) |
  | Blue tones | Sub-character (`\1`) |
  | Green tones | Characters `\2` and onward |
  | Gray | Choices you selected or text you entered |

  Frame colors are automatically adjusted to suit the brightness of the background. Ghost authors can change these colors by specifying values such as `sakura.icon.frame.color.r` in `descript.txt` (there are also `kero.` and `char*.` equivalents).
- **Status bar**<br>
  At the bottom of the window, the date and time of the latest speech are displayed in the format `Update : 年-月-日 時:分:秒`. The status bar does not appear when the Backlog is integrated into [Window mode](windowmode.md).

### How speech bubbles are grouped

- Consecutive speech by the same character is grouped into one speech bubble. A new bubble is created when the speaker changes or the surface changes.
- When multiple characters speak at once using `\_s`, their speech appears in one bubble, and their face images are combined side by side into one image. The frame uses the color of the first character.
- Each time a script finishes running, it marks a break in the conversation. The corners of bubbles facing a break are cut diagonally: the two top corners for the first bubble in a conversation, and the two bottom corners for the last.

## What is recorded

### Recorded

- Normal text displayed in the balloon. Sakura Script tags in the text are removed. Text is recorded regardless of whether voice synthesis is on or off, or whether it appeared instantly without waits.
- The text of a choice or anchor when you select it. It appears in a gray bubble.
- Text confirmed in an input box. It is not recorded if you cancel.

### Not recorded

- Text displayed as choices or anchors.
- Scripts that run entirely within a quick section enclosed by `\_q`. This prevents the history from filling up with displays from ghosts that use balloons like tooltips.
- Sections where voice synthesis is disabled with `\__v[disable]`.
- History after the ghost is closed. It is not saved to a file, so it starts empty the next time the ghost is launched.

For sections where a pronunciation is specified with `\__v[alternate,文字列]`, the specified string is recorded instead of the text displayed in the balloon. Characters displayed in a symbol font are replaced with “X” in the record so their contents cannot be read.

Records are kept separately for each ghost. Recording continues from the time you launch the ghost, even if the window is not open. Up to 100 speech bubbles are kept; beyond that, the oldest are removed first.

## Controls

- **Scroll**<br>
  Use the mouse wheel or the scrollbar on the right. While you are viewing the bottom, the window automatically follows new speech. If you have scrolled back, it stays at your current position.
- **Close**<br>
  Closing the window with the “×” in the title bar only hides it; recording continues. When you open it again, it appears at its previous position and size (minimum 320×240).<br>
  If you close the ghost while the window is open, it will open automatically the next time you launch that ghost. If you close it with “×” first, it will not open automatically.
- **Taskbar**<br>
  While open as a normal window, the ghost's name appears in the window title, and the window also appears on the taskbar.

## Using it in Window mode

In [Window mode](windowmode.md), when “Also integrate Backlog/Speech history” is on in the control menu (the default), the Backlog fits inside the same window as the ghost. No separate window appears on the desktop, so it can be included in a capture as is. When off, it appears as a separate window on the desktop.

While integrated, it behaves as follows:

- **Appearance**<br>
  It has no title bar or status bar and appears as a borderless panel. Within the window, it is always placed behind the ghost.<br>
  The base color changes to match the window background setting. If the background is white, gray, or black, it uses that color; if it is “Desktop,” it uses the desktop background color (the color shown around the wallpaper). If it is an image, it uses either the specified base color or the most frequently used color in the image (the dominant color). The text color depends on the brightness of the base color.<br>
  The size of the text, margins, and face images changes to match the ghost's balloon scale. This prevents the same speech from appearing at a different size than in the balloon.
- **Moving and resizing**<br>
  Drag the edge of the panel to resize it. Drag an empty area away from the edge to move it. It snaps into place when brought close to the edge of the window (it will not snap while the Ctrl key is held down).<br>
  When you move the cursor over it, a thin outline appears around the panel and an “×” button appears in the upper-right corner.
- **Switching integration**<br>
  When you switch, the Backlog stays in the same apparent position. Its position and size are saved both when integration is enabled and when it is disabled.
- **Screenshot**<br>
  The integrated Backlog is also included in “Screenshot...” in Window mode. If you select “PNG - Transparent background,” only the drawn portions, such as speech bubbles, remain.
