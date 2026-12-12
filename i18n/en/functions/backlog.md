# Backlog

This window lets you review what the ghost has said, as well as the choices you selected and the text you entered.<br>
If you missed something the ghost said, you can check the previous conversation.

The menu item is called “Backlog / Speech history”. This page refers to it as “Backlog”.

![Diagram of the Backlog window](../assets/screenshots/functions/backlog/window.svg)

## How to open

Open it using any of the following:

- “Utilities” → “Backlog / Speech history” in the right-click menu
- **Ctrl+B**
- Sakura Script `\![open,backlogviewer]`

The first time you open it, the view is positioned at the bottom, showing the latest speech. If you close and reopen it, the view stays at the previous position. If you select it while it is already open, its window comes to the front.

## Understanding the window

Older speech appears at the top and newer speech at the bottom. Each entry consists of a face image on the left and a speech bubble on the right.

- **Face image**<br>
  This shows the character's face as it appeared when they spoke. If there is no face image, only a thin gray frame appears.<br>
  The face remains as it was when the character spoke. Immediately after changing Dressup, only the face in the latest entry may be redrawn with the new appearance.
- **Speech bubble**<br>
  This contains the text that was spoken. The frame color indicates who spoke.

  | Frame color | Speaker |
  |---|---|
  | Red | Main character (`\0`) |
  | Blue | Sub-character (`\1`) |
  | Green | Characters `\2` and later |
  | Gray | Choices you selected or text you entered |

  Frame colors are adjusted automatically to match the background brightness. Ghost authors can change these colors by specifying values such as `sakura.icon.frame.color.r` in `descript.txt` (there are also `kero.` and `char*.` values).
- **Status bar**<br>
  The date and time of the latest speech appear at the bottom of the window in the format `Update : 年-月-日 時:分:秒`. The status bar is not shown when the Backlog is integrated in [Window mode](windowmode.md).

### How speech bubbles are grouped

- Consecutive speech by the same character is grouped into one bubble. A new bubble starts when the speaker or surface changes.
- When multiple characters speak at the same time using `\_s`, their speech appears in one bubble, with their faces combined into one image side by side. The frame color is that of the first character.
- Each time a script finishes running, it marks a break in the conversation. The corners of the bubbles facing the break are cut diagonally: the top two corners of the first bubble and the bottom two corners of the last bubble.

## What is recorded

### Recorded

- Normal text displayed in the balloon. Sakura Script tags in the text are removed. The text is recorded whether Voice synthesis is on or off, and whether or not it appeared instantly without waiting.
- The text of a choice or anchor when you select it. It appears in a gray bubble.
- Text confirmed in an input box. It is not recorded if you cancel.

### Not recorded

- Text displayed as a choice or anchor.
- Scripts that run entirely within a quick section enclosed by `\_q`. This prevents the history from filling up with content from ghosts that use balloons like tooltips.
- Sections where Voice synthesis is disabled with `\__v[disable]`.
- History after the ghost is closed. It is not saved to a file, so it starts empty the next time the ghost is launched.

For sections where pronunciation is specified with `\__v[alternate,文字列]`, the specified string is recorded instead of the text displayed in the balloon. Characters displayed in a symbol font are recorded as “X”.

Each ghost has a separate record. Recording starts when the ghost launches and continues even if the window is not open. Up to 100 bubbles are kept; when this limit is exceeded, the oldest are removed first.

## Controls

- **Scrolling**<br>
  Use the mouse wheel or the scrollbar on the right. While you are viewing the bottom, the view automatically follows new speech. If you are looking further back, it stays at your current position.
- **Closing**<br>
  Closing the window with “×” on the title bar only hides it; recording continues. When you reopen it, it appears at its previous position and size (minimum 320×240).<br>
  If you close the ghost while the window is open, it will also open automatically the next time you launch that ghost. If you close it with “×”, it will not open automatically.
- **Taskbar**<br>
  While open as a normal window, the window title shows the ghost's name, and the window also appears on the taskbar.

## Using it in Window mode

In [Window mode](windowmode.md), when “Also integrate Backlog / Speech history” is enabled in the controls menu (the default), the Backlog fits inside the same window as the ghost. Since no separate window appears on the desktop, you can include it in a capture as is. When disabled, it appears as a separate window on the desktop.

While integrated, it behaves as follows:

- **Appearance**<br>
  It appears as a borderless panel without a title bar or status bar. It is always placed behind the ghost within the window.<br>
  The base color changes according to the window background setting. When the background is white, gray, or black, it uses that color. For “Desktop”, it uses the desktop background color (the color visible around the wallpaper). For an image, it uses the specified base color or the most common color in the image (the dominant color). The text color depends on the brightness of the base color.<br>
  The size of the text, margins, and face images changes to match the ghost's balloon scaling. This keeps the same speech from appearing at different sizes in the balloon and the Backlog.
- **Moving and resizing**<br>
  Drag the edge of the panel to resize it. Drag an empty area away from the edges to move it. When moved near the edge of the window, it snaps into place (hold Ctrl to prevent snapping).<br>
  When you hover over it, a thin outline appears around it and a “×” button appears in the upper right.
- **Toggling integration**<br>
  The Backlog stays in the same visible position when you toggle integration. Its position and size are saved both when integrating and when separating it.
- **Screenshot**<br>
  The Window mode “Screenshot...” also captures the integrated Backlog. If you choose a format with a transparent background, such as “PNG transparent”, only the drawn elements, such as speech bubbles, remain.
