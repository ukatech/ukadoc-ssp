# Picture viewer

This viewer window displays image files and lets you perform simple operations such as resizing, rotating, and cropping, as well as saving or copying them in a different format.<br>
You can quickly view many image formats supported by SSP. You can open multiple images in tabs and switch between them.

It is useful for checking or converting images such as shell and balloon assets or photos you have taken.

## Supported image formats

The main supported image formats are listed below.<br>
Under "Support", **Throughout SSP** means formats that SSP can load by default (and that can also be used for shell and balloon assets), while **Viewer only** means formats that can be displayed only in this Picture viewer (via the OS's WIC codecs).

| Format | Extensions | Support | Notes |
|---|---|---|---|
| PNG / APNG | .png / .apng | Throughout SSP | Supports alpha (transparency). An external alpha channel from a .pna file with the same name can also be used. Also supports APNG (animated PNG). |
| WebP | .webp | Throughout SSP | Supports animation and transparency. |
| GIF | .gif | Throughout SSP | Supports animation and transparency. |
| MAG | .mag | Throughout SSP | Retro format (MAKICHAN GRAPHICS, from the PC-9801 era). |
| Pi | .pi | Throughout SSP | Retro format (Pi format from the PC-9801 era). |
| JPEG | .jpg / .jpeg | Throughout SSP | Automatically applies EXIF Orientation (the orientation recorded when the photo was taken). |
| BMP | .bmp | Throughout SSP | Windows bitmap. |
| TIFF | .tif / .tiff | Throughout SSP | Supports multiple pages (switch using Previous page / Next page). |
| X BitMap / X PixMap | .xbm / .xpm | Throughout SSP | Text-based image formats from the X Window system. |
| TGA | .tga | Throughout SSP | Truevision Targa. Supports transparency. |
| Netpbm (Portable anymap) | .pbm / .pgm / .ppm / .pam / .pnm / .pfm | Throughout SSP | Portable bitmap, graymap, and pixmap formats. .pfm is a floating-point (HDR) format. |
| PCX | .pcx | Throughout SSP | ZSoft Paintbrush. |
| QOI | .qoi | Throughout SSP | Quite OK Image Format. |
| ICO / CUR | .ico / .cur | Throughout SSP | Windows icon and cursor formats. Supports alpha (transparency). If multiple sizes are included, the largest is used. |
| ANI | .ani | Throughout SSP | Windows animated cursor. Supports animation and transparency, and follows the playback order and frame delays. |
| DLL/EXE | .dll / .exe | Throughout SSP | Lists the icons stored in DLL or EXE files and displays them one page at a time. |
| PSD | .psd | Throughout SSP | Adobe Photoshop. Can load individual layers as well as the merged image. |
| PSP | .psp / .pspimage | Throughout SSP | Paint Shop Pro, version 4.0 and later. Can load individual layers as well as the merged image. |
| OpenRaster | .ora | Throughout SSP | Can load individual layers as well as the merged image. |
| Krita | .kra | Throughout SSP | Can load individual layers as well as the merged image. |
| CLIP STUDIO | .clip | Throughout SSP | Can load individual layers as well as the merged image. |
| GIMP | .xcf | Throughout SSP | Can load individual layers, but not the merged image (the viewer composites the layers for display, so this is not a problem). |
| HEIF / HEIC | .heif / .heic | Viewer only | Requires the OS's "[HEIF Image Extensions](https://apps.microsoft.com/detail/9pmmsr1cgpwg)". |
| AVIF | .avif | Viewer only | Requires the OS's "[AV1 Video Extension](https://apps.microsoft.com/detail/9mvzqvxjbq9v)". |
| JPEG XR | .jxr / .wdp / .hdp | Viewer only | HD Photo. |
| DDS | .dds | Viewer only | DirectDraw Surface. Displays only the first frame. |
| Camera RAW | .cr2 / .nef / .arw, etc. | Viewer only | RAW formats from various manufacturers. Depends on the OS's "[Raw Image Extension](https://apps.microsoft.com/detail/9nctdw2w1bh8)". |

!!! tip "ヒント"

    "Viewer only" formats depend on the codecs (image extensions) installed in the OS. The table above lists common examples, and some may not be readable depending on your environment.<br>
    The "Viewer only" loading method also does not support animation or multiple pages, and always displays only the first frame.

## How to open it

You can open the Picture viewer using any of the following methods. There is only one window; if it is already open, it is brought to the front instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → "Functions" → "Picture viewer"**<br>
  Opens the viewer empty, with no image loaded.<br>
  ⇒ See also the "[Functions](index.md)" page.
- **Drag and drop an image file onto a ghost**<br>
  When you drop an image file onto a ghost, it automatically opens in this viewer if the ghost does not respond to the file.<br>
  The viewer will not open for a file that cannot be loaded as an image.
- **Drag and drop an image file into the viewer**<br>
  Drop an image file into the open viewer to open it in a new tab. You can drop it anywhere in the window. If you drop multiple files at once, they all open in tabs.<br>
  You can also open an image by dragging the image itself from a browser or similar application, even if it is not a file.
- **Sakura Script**<br>
  Use `\![open,pictureviewer,ファイル名]` to open a specified file. If you omit the file name, the viewer opens empty.
- **From Archive viewer or SSP messenger**<br>
  An image also opens in this viewer when you double-click it in the [Archive viewer](archiveviewer.md) or in the attachment list in [SSP messenger](sspim/sendto.md).

When you open a specified file, the ghost receives an `OnPictureViewerOpen` event.

If you open an image that is already open, its existing tab is selected instead of creating a new one.

Once the viewer is open, you can add more images as tabs using "Open image", pasting from the clipboard, or dragging and dropping into the viewer.<br>
The window remains open and empty even after you close the last tab. To close the window, use the × button in the upper-right corner.

## Screen layout

![Picture viewer screen layout (schematic)](../assets/screenshots/functions/pictureviewer/window.svg)

The diagram above shows the screen layout schematically; some details differ from the actual screen.

- **1. Toolbar**<br>
  The toolbar provides buttons for frequently used operations. Each button corresponds to a menu item, and its function appears when you hover over it. When no image is open, only Open image, Paste, background switching, and Make top-left color transparent are available.<br>
  The Trim, Flip horizontally, and Make top-left color transparent buttons appear pressed when enabled. Each press of the background switch cycles through white→black→checkerboard, and the icon shows the current background.
- **2. Tabs**<br>
  A tab appears for each open image. Click a tab to switch the displayed image. For images with multiple frames, "\[current/total\]" is appended to the name in the tab and title bar.
- **3. Image display area**<br>
  This is where the image is displayed. Scrollbars appear when the image is larger than the area. Immediately after opening an image, Fit to window is enabled, so even small images are enlarged to fit the window.
- **4. Layer panel**<br>
  This appears for images with layers, such as PSD files. For details, see [Images with layers](#レイヤーを持つ画像).
- **5. Status bar**<br>
  The right side at the bottom of the window shows "Dimensions (width × height)", "Zoom level", "Rotation angle" (with `<|>` also shown when flipped horizontally), and "Format". The dimensions reflect the current displayed size after rotation.<br>
  For formats such as WebP that use the same extension for different compression methods, `(lossless)` or `(lossy)` is appended to the format. For animations that use different methods across frames, `(mixed)` is shown.<br>
  While trimming, the selected area appears on the left in the form "left,top,right,bottom (width x height)".
- **6. Menu**<br>
  You can perform all operations from File, Edit, and View (see below for details).

## Top menu

### File

- **Open image...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected images in new tabs. You can select multiple files. Files that cannot be loaded as images are ignored.
- **Reload\[Ctrl - R / F5\]**<br>
  Reloads the currently displayed image from disk.<br>
  Images opened from files are automatically reloaded when external changes are detected, but you can use this to reload them manually. Nothing happens for images pasted from the clipboard because there is no source file to reload.
- **Save as...\[Ctrl - S\]**<br>
  Saves the displayed image. You can choose PNG, BMP, JPEG, or WebP (lossless or lossy) as the format.<br>
  If the image has been rotated, flipped horizontally, trimmed, or resized, it is saved as displayed.

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies the displayed image to the clipboard, preserving transparency.<br>
  If the image is rotated, flipped, or trimmed, it is copied as displayed.
- **Paste\[Ctrl - V\]**<br>
  Imports an image from the clipboard into a new tab. Nothing happens if there is no image on the clipboard.<br>
  The imported tab is named "\[Clipboard\]", and the image is treated as PNG.
- **Resize...**<br>
  Resizes the image using the width and height specified in a dialog.<br>
  You can choose "Pixels" or "Percent" as the unit. "Maintain aspect ratio" is enabled by default. The maximum dimension is 20000 pixels per side. The dialog shows the size before and after resizing, as well as estimated file sizes when saved as PNG and JPEG.<br>
  The original image data is retained, and specifying the original dimensions restores the original image.
- **Trim**<br>
  Toggles trim (crop) mode on and off.<br>
  When enabled, you can drag the mouse over the image to select the area to crop. Only that area is included when saving or copying.

### View

- **Actual size\[Ctrl - 0\]**<br>
  Resets the zoom level to 100% (actual size).
- **Zoom in\[Ctrl - +\] / Zoom out\[Ctrl - -\]**<br>
  Enlarges or reduces the display by a factor of 1.25 at a time. The zoom level ranges from 5% to 1600%.
- **Fit to window**<br>
  Automatically adjusts the zoom level so the entire image fits in the window. It adjusts when the window is resized.
- **Specify zoom level...**<br>
  Displays the image at a zoom level (%) entered directly in a dialog. You can enter a value from 1 to 1000; values outside this range only cause a sound to play.
- **Previous page / Next page**<br>
  Moves to the previous or next frame (page) in a multipage TIFF or animated image.
- **Rotate left / Rotate right**<br>
  Rotates the display 90 degrees left or right at a time. This is a display rotation and does not change the original image data (but is reflected when saving or copying).
- **Flip horizontally**<br>
  Flips the display horizontally (mirror image). This is also a display operation and does not change the original image data.
- **Black background / White background / Checkerboard background**<br>
  Switches the background behind transparent areas (the default is checkerboard). Use this to check how transparent areas appear.<br>
  This setting applies to all tabs and is retained for the next launch.
- **Make top-left color transparent**<br>
  Treats areas matching the color at the top left of the image (coordinates 0,0) as transparent for display only. This is useful for checking how an image without a transparent background looks with transparency.<br>
  This setting applies to all tabs and is retained for the next launch.

!!! tip "ヒント"

    Make top-left color transparent only works on images that do not already have transparency (alpha). For images that already contain transparent areas, it is not applied even when enabled, to prevent unintended areas from disappearing.<br>
    This setting affects only the display. Saved or copied content is unchanged.

## Mouse and keyboard controls

Turn the mouse wheel to zoom in or out around the cursor. Use the scroll bars to scroll.<br>
You can close a tab by middle-clicking it, clicking its “×” button, or right-clicking it and selecting “Close”.<br>
In Trim mode, drag over the image to select the area to crop.

The main keyboard shortcuts are listed below.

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

The zoom level ranges from 5% to 1600%, with each zoom step changing it by a factor of 1.25.<br>
The mouse wheel zooms around the cursor, so you can quickly enlarge the area you want to see. While “Fit to window” is enabled, the zoom level keeps the entire image within the window.<br>
At 150% or greater, pixels are enlarged without interpolation.

### Rotation and horizontal flipping

You can rotate the image left or right (in 90-degree increments) and flip it horizontally. These operations only affect the display; they do not modify the original image data.<br>
For JPEG images, the orientation information stored in the file (EXIF Orientation) is automatically applied as rotation and flipping when the image is opened.

!!! tip "ヒント"

    If you use “Save as” or “Copy” after rotating or flipping an image, the result uses the orientation shown on screen.<br>
    Moving between pages or reloading resets rotation and flipping. Resizing preserves them.

### Background and transparency display

You can choose black, white, or a checkerboard as the background behind transparent areas (the default is checkerboard). The checkerboard uses alternating tiles to make transparent areas easy to see.<br>
Combined with “Make top-left color transparent”, this lets you check how an image without a transparent color looks with transparency.

### Resizing and cropping

“Resize” scales the image to the specified width and height. The original image is retained, so you can restore its original dimensions.<br>
Turn on “Trim” and drag over the image to select the area to crop. The selection is shown with a dashed border, and its coordinates appear on the left side of the status bar. You can drag again to change the selection. The selected area is used when saving or copying.<br>
Trim is set per tab and does not change the original image. The selection follows rotation and horizontal flipping, but is cleared when you change pages, resize, or reload.

### Saving and copying

“Save as” lets you choose PNG, BMP, JPEG, or WebP (lossless or lossy). Lossless WebP preserves image quality, while lossy WebP can reduce file size.<br>
The format initially selected in the save dialog matches the original image format. For a WebP original, the selection also matches whether it was saved as lossless or lossy.<br>
If the original is a JPEG file and you save it as JPEG without resizing or cropping, it is not re-encoded. Image quality does not degrade, and rotation and flipping are written as EXIF orientation information without changing the pixels. Other metadata (such as EXIF, ICC, XMP, and comments) is not retained.<br>
“Copy” sends the image to the clipboard with transparency preserved, so you can paste it with transparent areas into a compatible application.

### Automatic reloading

When a file opened as an image is updated by external software, the viewer automatically detects the change and refreshes the display after about 1 second. This is useful for checking an image in the viewer while editing it.<br>
If the image cannot be loaded, for example because it is still being written, the current display is retained and the file is read again the next time it is updated. The current page, zoom level, and scroll position are preserved.

### Multipage images and animations

For multipage TIFFs and animated images such as GIF, APNG, and WebP, you can use “Previous page” and “Next page” to inspect individual frames (they do not play automatically).<br>
Click the “Page list” button on the toolbar to display a list of pages and jump directly to the one you select.

### Layered images

Images with layers, such as PSD, PSP, OpenRaster, Krita, CLIP STUDIO, and GIMP files, are displayed as a single composite image. There is no page navigation.<br>
The layer panel on the right lists layers starting from the bottom. Each row has the form “opacity layer name blend mode”, and layers within groups are named “group name::layer name”.

- **Click** the visibility icon at the left end of a row to toggle that layer on or off and recomposite the image. Recompositing may take a little time.
- **Drag** the boundary next to the panel to change its width.
- For layered images, the “Page list” button on the toolbar opens or closes the layer panel.

Compositing takes opacity, blend modes, and clipping into account. Saving and copying use the composite as currently displayed.<br>
Showing or hiding layers in the layer panel only affects the display; the image file is not changed.
