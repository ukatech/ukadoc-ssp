# Picture viewer

This viewer window displays image files and lets you perform simple operations such as resizing, rotating and trimming, as well as save or copy images in a different format.<br>
You can quickly check many image formats supported by SSP. You can open multiple images in tabs and switch between them.

It is useful for checking or converting small images, such as shell and balloon assets or photographs.

## Supported image formats

The main supported image formats are listed below.<br>
Under “Support,” **Throughout SSP** means formats that SSP can load by default (including for shell and balloon assets), while **Viewer only** means formats that can only be displayed in this Picture viewer (through the OS WIC codec).

| Format | Extensions | Support | Notes |
|---|---|---|---|
| PNG / APNG | .png / .apng | Throughout SSP | Supports alpha (transparency). An external alpha file with the same name and a .pna extension can also be used. Also supports APNG (animated PNG). |
| WebP | .webp | Throughout SSP | Supports animation and transparency. |
| GIF | .gif | Throughout SSP | Supports animation and transparency. |
| MAG | .mag | Throughout SSP | Retro format (MAKICHAN GRAPHICS, from the PC-9801 era). |
| Pi | .pi | Throughout SSP | Retro format (Pi format from the PC-9801 era). |
| JPEG | .jpg / .jpeg | Throughout SSP | Automatically applies EXIF Orientation (orientation information recorded when the photo was taken). |
| BMP | .bmp | Throughout SSP | Windows bitmap. |
| TIFF | .tif / .tiff | Throughout SSP | Supports multiple pages (switch with Previous page / Next page). |
| X BitMap / X PixMap | .xbm / .xpm | Throughout SSP | Text-based image formats for the X Window System. |
| TGA | .tga | Throughout SSP | Truevision Targa. Supports transparency. |
| Netpbm (Portable anymap) | .pbm / .pgm / .ppm / .pam / .pnm / .pfm | Throughout SSP | Portable bitmap, graymap and pixmap formats. .pfm is a floating-point (HDR) format. |
| PCX | .pcx | Throughout SSP | ZSoft Paintbrush. |
| QOI | .qoi | Throughout SSP | Quite OK Image Format. |
| ICO / CUR | .ico / .cur | Throughout SSP | Windows icon and cursor formats. Supports alpha (transparency). If multiple sizes are included, the largest is used. |
| ANI | .ani | Throughout SSP | Windows animated cursor. Supports animation and transparency, and follows the playback order and frame delays. |
| DLL/EXE | .dll / .exe | Throughout SSP | Lists icons stored in DLL or EXE files and displays them one page at a time. |
| PSD | .psd | Throughout SSP | Adobe Photoshop. Individual layers can be loaded in addition to the merged image. |
| PSP | .psp / .pspimage | Throughout SSP | Paint Shop Pro. Version 4.0 or later. Individual layers can be loaded in addition to the merged image. |
| OpenRaster | .ora | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| Krita | .kra | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| CLIP STUDIO | .clip | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| GIMP | .xcf | Throughout SSP | Individual layers can be loaded, but not the merged image (this is not a problem in the viewer, which composites the layers for display). |
| HEIF / HEIC | .heif / .heic | Viewer only | Requires the OS [HEIF Image Extensions](https://apps.microsoft.com/detail/9pmmsr1cgpwg). |
| AVIF | .avif | Viewer only | Requires the OS [AV1 Video Extension](https://apps.microsoft.com/detail/9mvzqvxjbq9v). |
| JPEG XR | .jxr / .wdp / .hdp | Viewer only | HD Photo. |
| DDS | .dds | Viewer only | DirectDraw Surface. Displays only the first frame. |
| Camera RAW | .cr2 / .nef / .arw and others | Viewer only | RAW formats from various manufacturers. Depends on the OS [Raw Image Extension](https://apps.microsoft.com/detail/9nctdw2w1bh8). |

!!! tip "ヒント"

    “Viewer only” formats depend on the codecs (image extensions) installed on your OS. The table above lists common examples, but some may not be readable in your environment.<br>
    The “Viewer only” loading method does not support animation or multiple pages and always displays only the first frame.

## How to open

You can open the Picture viewer in any of the following ways. There is only one viewer window, so if it is already open, it comes to the foreground instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → “Utilities” → “Picture viewer”**<br>
  Opens the viewer with no image loaded.<br>
  ⇒ See also the [Utilities menu](index.md) page.
- **Drag and drop an image file onto a ghost**<br>
  If you drop an image file onto a ghost and the ghost does not respond to it, the file automatically opens in this viewer.<br>
  The viewer does not start if the file cannot be loaded as an image.
- **Drag and drop an image file into the viewer**<br>
  Drop an image file into the open viewer to open it in a new tab. You can drop it anywhere in the window. If you drop multiple files at once, each opens in a tab.<br>
  You can also drag in an image directly from a browser or similar application, even if it is not a file.
- **Sakura Script**<br>
  Use `\![open,pictureviewer,ファイル名]` to specify and open a file. Omit the file name to open the viewer empty.
- **From Archive viewer or SSP messenger**<br>
  Images also open in this viewer when you double-click them in [Archive viewer](archiveviewer.md) or in the attachment list in [SSP messenger](sspim/sendto.md).

When you open a specified file, the ghost receives an `OnPictureViewerOpen` event.

If you open an image that is already open, its existing tab is selected instead of creating a new one.

Once the viewer is open, you can add more images as tabs using “Open image,” pasting from the clipboard, or dragging and dropping into the viewer.<br>
Even after you close the last tab, the empty window remains open. To close the window, use the × button in the upper-right corner.

## Screen layout

![Picture viewer screen layout (diagram)](../assets/screenshots/functions/pictureviewer/window.svg)

The diagram above shows the screen layout. Some details differ from the actual screen.

- **1. Toolbar**<br>
  Provides buttons for frequently used actions. Each button corresponds to a menu item, and its function name appears when you hover over it. When no image is open, only "Open image", "Paste", the background switcher, and Make top-left color transparent are available.<br>
  The Trim, Flip horizontally, and Make top-left color transparent buttons appear pressed when enabled. Each press of the background switcher cycles through "white→black→checkerboard", and the icon indicates the current background.
- **2. Tabs**<br>
  A tab appears for each open image. Click a tab to switch the displayed image. For images with multiple frames, "\[current/total\]" appears after the name in the tab and title bar.
- **3. Image display area**<br>
  This is where the image is displayed. Scrollbars appear if the image is larger than the area. Immediately after opening an image, Fit to window is enabled, and even small images are enlarged to fit the window.
- **4. Layer panel**<br>
  Appears for images with layers, such as PSD files. For details, see "[Images with layers](#レイヤーを持つ画像)".
- **5. Status bar**<br>
  The right side at the bottom of the window shows "dimensions (width×height)", "zoom level", "rotation angle (with `<|>` shown when flipped horizontally)", and "format". The dimensions reflect the current visible size after rotation.<br>
  For formats such as WebP that use different compression methods with the same extension, `(lossless)` or `(lossy)` appears after the format. If the compression method varies between frames of an animation, `(mixed)` appears instead.<br>
  While trimming, the selected area appears on the left as "left,top,right,bottom (widthxheight)".
- **6. Menu**<br>
  All actions are available from "File", "Edit", and "View" (see below for details).

## Top menu

### File

- **Open image...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected images in new tabs. You can select multiple files. Files that cannot be loaded as images are ignored.
- **Reload\[Ctrl - R / F5\]**<br>
  Reloads the currently displayed image from disk.<br>
  Images opened from files are automatically reloaded when external changes are detected, but you can use this to reload them manually. Nothing happens for images pasted from the clipboard because there is no source file to reload.
- **Save as...\[Ctrl - S\]**<br>
  Saves the displayed image. You can choose PNG, BMP, JPEG, or WebP (lossless or lossy) as the format.<br>
  If the image has been rotated, flipped horizontally, trimmed, or resized, it is saved as it appears.

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies the displayed image to the clipboard, preserving transparency.<br>
  If the image has been rotated, flipped, or trimmed, it is copied as it appears.
- **Paste\[Ctrl - V\]**<br>
  Imports the image on the clipboard into a new tab. Nothing happens if there is no image on the clipboard.<br>
  The imported tab is named "\[Clipboard\]", and the image is treated as PNG.
- **Resize...**<br>
  Resizes the image using the width and height specified in a dialog.<br>
  You can choose "Pixels" or "Percent" as the unit. "Maintain aspect ratio" is on by default. The maximum size is 20000 pixels per side. The dialog shows the dimensions before and after resizing, along with estimated file sizes when saved as PNG and JPEG.<br>
  The original image data is retained, and specifying the original dimensions restores the original image.
- **Trim**<br>
  Turns trim mode on or off.<br>
  When enabled, you can drag the mouse over the image to select an area to crop. Only that area is saved or copied.

### View

- **Actual size\[Ctrl - 0\]**<br>
  Resets the zoom level to 100% (actual size).
- **Zoom in\[Ctrl - +\] / Zoom out\[Ctrl - -\]**<br>
  Zooms the display in or out by a factor of 1.25. The zoom level ranges from 5% to 1600%.
- **Fit to window**<br>
  Automatically adjusts the zoom level so the entire image fits in the window. It adjusts when the window is resized.
- **Set zoom level...**<br>
  Opens a dialog where you can directly enter a zoom level (%) for the display. You can enter a value from 1 to 1000; values outside this range only trigger a sound.
- **Previous page / Next page**<br>
  Moves to the previous or next frame (page) in a multipage TIFF or animated image.
- **Rotate left / Rotate right**<br>
  Rotates the display 90 degrees to the left or right. This changes only the display, not the original image data (but the rotation is reflected when saving or copying).
- **Flip horizontally**<br>
  Flips the display horizontally (mirror image). This also changes only the display, not the original image data.
- **Black background / White background / Checkerboard background**<br>
  Changes the background behind transparent areas (checkerboard by default). Use this to check how transparent areas look.<br>
  This setting applies to all tabs and is retained the next time you start the viewer.
- **Make top-left color transparent**<br>
  Treats areas matching the color at the top-left of the image (coordinates 0,0) as transparent in the display only. This is useful for checking how an image without a transparent background looks with transparency.<br>
  This setting applies to all tabs and is retained the next time you start the viewer.

!!! tip "ヒント"

    "Make top-left color transparent" works only on images that do not already have transparency (alpha). For images that already contain transparent areas, it is not applied even when enabled, to prevent unintended areas from disappearing.<br>
    This setting affects only the display. It does not change what is saved or copied.

## Mouse and keyboard controls

Use the mouse wheel to zoom in or out around the cursor position. Use the scrollbars to scroll.<br>
You can close a tab by middle-clicking it, clicking its "×" button, or right-clicking it and selecting "Close".<br>
In Trim mode, drag over the image to select the area to crop.

The main keyboard shortcuts are as follows.

| Key | Function |
|---|---|
| Ctrl - O | Open image |
| Ctrl - R / F5 | Reload |
| Ctrl - S | Save as |
| Ctrl - C | Copy |
| Ctrl - V | Paste |
| Ctrl - 0 | Actual size (100%) |
| Ctrl - + | Zoom in |
| Ctrl - - | Zoom out |
| Ctrl - W | Close tab |
| Ctrl - Tab | Switch to next tab |
| Ctrl - Shift - Tab | Switch to previous tab |

## Feature details

### Zooming

The zoom level ranges from 5% to 1600%, and each zoom step changes it by a factor of 1.25.<br>
The mouse wheel zooms around the cursor position, so you can quickly enlarge the area you want to see. While "Fit to window" is active, the zoom level keeps the entire image within the window.<br>
At zoom levels of 150% or higher, pixels are enlarged without interpolation.

### Rotation and horizontal flipping

You can rotate the image left or right (in 90-degree increments) and flip it horizontally. These operations affect only the display; the original image data is not modified.<br>
For JPEG files, the orientation information in the file (EXIF Orientation) is automatically applied as rotation and flipping when the image is opened.

!!! tip "ヒント"

    If you use "Save as" or "Copy" after rotating or flipping the image, it is output in the orientation shown.<br>
    Changing pages or reloading resets the rotation and flipping. Resizing leaves them unchanged.

### Background and transparency display

You can choose a black, white, or checkerboard background behind transparent areas (the default is checkerboard). The checkerboard uses alternating tiles to make transparent areas easy to see.<br>
Combine this with "Make top-left color transparent" to see how an image without a transparent color looks with transparency.

### Resize and Trim

"Resize" scales the image to the specified width and height. The original image is retained, so you can return to its original dimensions.<br>
Turn on "Trim" and drag over the image to select the area to crop. The area is shown with a dashed outline, and its coordinates appear on the left side of the status bar. You can drag again to redefine the area. The selected area is used when saving or copying.<br>
Trim is set per tab and does not change the original image. The selection follows rotation and horizontal flipping, and is cleared when you change pages, resize, or reload.

### Saving and copying

"Save as" lets you choose PNG, BMP, JPEG, or WebP (lossless or lossy). Lossless WebP preserves image quality, while lossy WebP can reduce file size.<br>
The format initially selected in the save dialog matches the original image format. For WebP images, it also matches whether the original was saved as lossless or lossy.<br>
If the original file is a JPEG and you save it as JPEG without resizing or trimming, it is not re-encoded. Image quality does not degrade, and rotation and flipping are written as EXIF orientation information without changing the pixels. Metadata other than orientation (such as EXIF, ICC, XMP, and comments) is not retained.<br>
"Copy" sends the image to the clipboard with transparency preserved, so you can paste it with transparent areas intact into compatible applications.

### Automatic reload

When an image opened from a file is updated by external software, the viewer detects the change automatically and refreshes the display after about 1 second. This is useful for checking an image in the viewer while editing it.<br>
If the file cannot be loaded, for example because it is still being written, the viewer keeps the current display and reloads it the next time the file is updated. The current page, zoom level, and scroll position are preserved.

### Multipage images and animation

For multipage TIFF files and animated images such as GIF, APNG, and WebP, you can use "Previous page" and "Next page" to examine individual frames (they do not play automatically).<br>
Click the "Page list" button on the toolbar to display a list of pages and jump directly to a selected page.

### Layered images

Images with layers, such as PSD, PSP, OpenRaster, Krita, CLIP STUDIO, and GIMP files, are displayed as a single composite image. There is no page navigation.<br>
The layer panel on the right lists layers from the bottom up. Each row has the form "Opacity Layer name Blend mode", and layers in a group are named "Group name::Layer name".

- **Click** the icon at the left edge of a row to toggle that layer's visibility and recomposite the image. Recompositing may take a little time.
- **Drag** the boundary next to the panel to change its width.
- For layered images, the "Page list" button on the toolbar opens and closes the layer panel.

Compositing takes opacity, blend modes, and clipping into account. Saving and copying use the composite as currently displayed.<br>
Layer visibility settings affect only the display; the image file is not changed.
