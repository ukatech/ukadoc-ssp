# Picture viewer

This viewer window displays image files and lets you perform simple operations such as resizing, rotation, and trimming, as well as save or copy images in different formats.<br>
You can quickly view many of the image formats supported by SSP. You can open multiple images in tabs and switch between them.

It is useful for checking or converting small images, such as shell and balloon assets or photos you have taken.

## Supported image formats

The main supported image formats are listed below.<br>
Under “Support,” **Throughout SSP** means formats that SSP can load natively, including for shell and balloon assets, while **Viewer only** means formats that can only be displayed in this Picture viewer, through the OS's WIC codecs.

| Format | Extension | Support | Notes |
|---|---|---|---|
| PNG / APNG | .png / .apng | Throughout SSP | Supports alpha transparency. Can also use an external alpha channel from a .pna file with the same name. Also supports APNG (animated PNG). |
| WebP | .webp | Throughout SSP | Supports animation and transparency. |
| GIF | .gif | Throughout SSP | Supports animation and transparency. |
| MAG | .mag | Throughout SSP | Retro format (MAKICHAN GRAPHICS, from the PC-9801 era). |
| Pi | .pi | Throughout SSP | Retro format (Pi format from the PC-9801 era). |
| JPEG | .jpg / .jpeg | Throughout SSP | Automatically applies EXIF Orientation information. |
| BMP | .bmp | Throughout SSP | Windows bitmap. |
| TIFF | .tif / .tiff | Throughout SSP | Supports multiple pages, which you can switch between using previous page and next page. |
| X BitMap / X PixMap | .xbm / .xpm | Throughout SSP | Text-based image formats used by the X Window System. |
| TGA | .tga | Throughout SSP | Truevision Targa. Supports transparency. |
| Netpbm (Portable anymap) | .pbm / .pgm / .ppm / .pam / .pnm / .pfm | Throughout SSP | Portable bitmap, graymap, and pixmap formats. .pfm is a floating-point (HDR) format. |
| PCX | .pcx | Throughout SSP | ZSoft Paintbrush. |
| QOI | .qoi | Throughout SSP | Quite OK Image Format. |
| ICO / CUR | .ico / .cur | Throughout SSP | Windows icon and cursor formats. Supports alpha transparency. When multiple sizes are included, the largest is used. |
| ANI | .ani | Throughout SSP | Windows animated cursor. Supports animation and transparency, and follows the specified playback order and frame delays. |
| DLL/EXE | .dll / .exe | Throughout SSP | Lists icons stored in DLL or EXE files and displays them one page at a time. |
| PSD | .psd | Throughout SSP | Adobe Photoshop. Individual layers can be loaded in addition to the merged image. |
| PSP | .psp / .pspimage | Throughout SSP | Paint Shop Pro. Version 4.0 and later. Individual layers can be loaded in addition to the merged image. |
| OpenRaster | .ora | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| Krita | .kra | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| CLIP STUDIO | .clip | Throughout SSP | Individual layers can be loaded in addition to the merged image. |
| GIMP | .xcf | Throughout SSP | Individual layers can be loaded. The merged image cannot be loaded, but this is not a problem because the viewer composites the layers for display. |
| HEIF / HEIC | .heif / .heic | Viewer only | Requires the OS's [HEIF Image Extensions](https://apps.microsoft.com/detail/9pmmsr1cgpwg). |
| AVIF | .avif | Viewer only | Requires the OS's [AV1 Video Extension](https://apps.microsoft.com/detail/9mvzqvxjbq9v). |
| JPEG XR | .jxr / .wdp / .hdp | Viewer only | HD Photo. |
| DDS | .dds | Viewer only | DirectDraw Surface. Only the first frame is displayed. |
| Camera RAW | .cr2 / .nef / .arw and others | Viewer only | RAW formats from various manufacturers. Depends on the OS's [Raw Image Extension](https://apps.microsoft.com/detail/9nctdw2w1bh8). |

!!! tip "ヒント"

    “Viewer only” formats depend on codecs (image extensions) installed in the OS. The table above lists common examples, but some may not be readable in your environment.<br>
    The “Viewer only” loading method does not support animation or multiple pages and always displays only the first frame.

## How to open

You can open Picture viewer using any of the following methods. Only one window is used; if it is already open, it is brought to the front instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → Features → Picture viewer**<br>
  Opens the viewer empty, with no image loaded.<br>
  ⇒ See also the [Features menu](index.md) page.
- **Drag and drop an image file onto a ghost**<br>
  If you drop an image file onto a ghost and the ghost does not respond to the file, it automatically opens in this viewer.<br>
  If the file cannot be loaded as an image, the viewer does not open.
- **Drag and drop an image file onto the viewer**<br>
  Drop an image file onto the open viewer to open it in a new tab. You can drop it anywhere in the window. If you drop multiple files at once, each opens in a tab.<br>
  You can also drag in an image directly from a browser or similar application, even if it is not a file.
- **Sakura Script**<br>
  Use `\![open,pictureviewer,ファイル名]` to open a specified file. Omit the filename to open the viewer empty.
- **From Archive viewer or SSP messenger**<br>
  This viewer also opens when you double-click an image in [Archive viewer](archiveviewer.md) or in the attachment list in [SSP messenger](sspim/sendto.md).

When you open a specified file, the ghost receives an `OnPictureViewerOpen` event.

If you open an image that is already open, its existing tab is selected instead of creating a new one.

Once the viewer is open, you can add more images as tabs using Open image, pasting from the clipboard, or dragging and dropping them into the viewer.<br>
Closing the last tab leaves the window open and empty. To close the window, use the × button in the upper-right corner.

## Screen layout

![Picture viewer screen layout (schematic)](../assets/screenshots/functions/pictureviewer/window.svg)

The diagram above shows the screen layout; some details differ from the actual screen.

- **1. Toolbar**<br>
  Buttons provide quick access to frequently used operations. Each corresponds to a menu item, and its name appears when you hover over it. When no image is open, only Open image, Paste, the background switch, and Make top-left color transparent are available.<br>
  The Trim, Flip horizontal, and Make top-left color transparent buttons appear pressed when enabled. The background switch cycles through white→black→checkerboard with each click, and its icon shows the current background.
- **2. Tabs**<br>
  A tab appears for each open image. Click a tab to switch the displayed image. For images with multiple frames, "\[current/total\]" is appended to the name on the tab and title bar.
- **3. Image display area**<br>
  This area displays the image. Scrollbars appear when the image is larger than the area. When an image is first opened, Fit to window is enabled, and even small images are enlarged to fit the window.
- **4. Layers panel**<br>
  This appears for images with layers, such as PSD files. For details, see "[Images with layers](#レイヤーを持つ画像)".
- **5. Status bar**<br>
  The right side at the bottom of the window shows the dimensions (width × height), zoom level, rotation angle (with `<|>` when flipped horizontally), and format. The dimensions reflect the current apparent size after rotation.<br>
  For formats such as WebP, where different compression methods use the same extension, `(lossless)` or `(lossy)` is appended to the format. If the method differs between animation frames, `(mixed)` is shown.<br>
  While trimming, the selected area appears on the left in the form "left,top,right,bottom (width x height)".
- **6. Menu**<br>
  All operations are available from File, Edit, and View (see below for details).

## Top menu

### File

- **Open image...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected images in new tabs. You can select multiple files. Files that cannot be loaded as images are ignored.
- **Reload\[Ctrl - R / F5\]**<br>
  Reloads the currently displayed image from disk.<br>
  Images opened from files are automatically reloaded when external changes are detected, but you can use this to reload them manually. Nothing happens for images pasted from the clipboard, as there is no source file to reload.
- **Save as...\[Ctrl - S\]**<br>
  Saves the displayed image. You can choose PNG, BMP, JPEG, or WebP (lossless or lossy).<br>
  Any rotation, horizontal flip, trimming, or resizing is reflected in the saved image.

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies the displayed image to the clipboard, preserving its transparency.<br>
  Any rotation, flipping, or trimming is reflected in the copied image.
- **Paste\[Ctrl - V\]**<br>
  Imports an image from the clipboard as a new tab. Nothing happens if there is no image.<br>
  The imported tab is named "\[Clipboard\]", and its format is treated as PNG.
- **Resize...**<br>
  Resizes the image to the width and height specified in the dialog.<br>
  You can choose pixels or percent as the unit. Maintain aspect ratio is on by default. The maximum is 20000 pixels per side. The dialog shows the original and new dimensions, as well as estimated file sizes when saved as PNG and JPEG.<br>
  The original image data is retained, and specifying the original dimensions restores the original image.
- **Trim**<br>
  Toggles trim (crop) mode on and off.<br>
  When enabled, you can drag over the image to select an area to crop. Only that area is saved or copied.

### View

- **Actual size\[Ctrl - 0\]**<br>
  Resets the zoom level to 100% (actual size).
- **Zoom in\[Ctrl - +\] / Zoom out\[Ctrl - -\]**<br>
  Increases or decreases the zoom by a factor of 1.25. The zoom range is 5% to 1600%.
- **Fit to window**<br>
  Automatically adjusts the zoom so the entire image fits in the window. It adapts when the window is resized.
- **Set zoom...**<br>
  Enter a zoom level (%) directly in the dialog. Values from 1 to 1000 are accepted; an out-of-range value only produces a sound.
- **Previous page / Next page**<br>
  Moves to the previous or next frame (page) of a multipage TIFF or animated image.
- **Rotate left / Rotate right**<br>
  Rotates the display left or right in 90-degree increments. This affects the display only and does not change the original image data (but is reflected when saving or copying).
- **Flip horizontal**<br>
  Flips the display horizontally (mirror image). This is also a display operation and does not change the original image data.
- **Black background / White background / Checkerboard background**<br>
  Changes the background behind transparent areas (checkerboard by default). Use this to check how transparent areas appear.<br>
  This setting applies to all tabs and is retained the next time you launch the viewer.
- **Make top-left color transparent**<br>
  Treats areas matching the color at the top-left corner of the image (coordinates 0,0) as transparent for display only. This is useful for checking how an image without a transparent background color looks with transparency.<br>
  This setting applies to all tabs and is retained the next time you launch the viewer.

!!! tip "ヒント"

    Make top-left color transparent works only on images that do not already have transparency (alpha). For images that already have transparent areas, it is not applied even when enabled, to prevent unintended areas from disappearing.<br>
    This setting affects the display only. It does not change what is saved or copied.

## Mouse and keyboard controls

Use the mouse wheel to zoom in or out around the cursor. Use the scrollbars to scroll.<br>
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

The zoom range is 5% to 1600%, and each zoom-in or zoom-out step changes the scale by a factor of 1.25.<br>
The mouse wheel zooms around the cursor, so you can quickly enlarge the area you want to see. While “Fit to window” is enabled, the zoom level always keeps the entire image within the window.<br>
At 150% or higher, pixels are enlarged without interpolation.

### Rotation and horizontal flipping

You can rotate the image left or right (in 90-degree increments) and flip it horizontally. These operations affect only the display; the original image data is not modified.<br>
For JPEG images, the orientation information stored in the file (EXIF Orientation) is automatically applied as rotation and flipping when the image is opened.

!!! tip "ヒント"

    If you use “Save as” or “Copy” after rotating or flipping an image, the output uses the orientation shown on screen.<br>
    Changing pages or reloading resets the rotation and flipping. Resizing leaves them unchanged.

### Background and transparent areas

You can choose a black, white, or checkerboard background for transparent areas (the default is checkerboard). The checkerboard uses alternating tiles to make transparent areas easy to see.<br>
Combined with “Make top-left color transparent”, this lets you check how an image without a transparent color looks with transparency.

### Resizing and trimming

“Resize” scales the image to the specified width and height. The original image is retained, so you can also return to its original dimensions.<br>
Turn on “Trim” and drag over the image to select the area to crop. The selection is shown with a dashed outline, and its coordinates appear on the left side of the status bar. You can drag again to change the selection. The selected area is used when saving or copying.<br>
Trimming is a per-tab setting and does not change the original image. The selection follows rotation and horizontal flipping, and is cleared when you change pages, resize, or reload.

### Saving and copying

With “Save as”, you can choose PNG, BMP, JPEG, or WebP (lossless or lossy). Lossless WebP preserves image quality, while lossy WebP can reduce file size.<br>
The format initially selected in the save dialog matches the original image format. For a WebP original, the selection also reflects whether it was saved as lossless or lossy.<br>
If the original file is JPEG and you save it as JPEG without resizing or trimming, it is not re-encoded. Image quality does not degrade, and rotation and flipping are written as EXIF orientation information without changing the pixels. Metadata other than orientation (such as EXIF, ICC, XMP, and comments) is not retained.<br>
“Copy” sends the image to the clipboard with transparency preserved, so you can paste it into a compatible app with its transparent areas intact.

### Automatic reloading

When an image opened from a file is updated by external software, the viewer automatically detects the change and refreshes the display after about 1 second. This is useful for checking an image in the viewer while editing it.<br>
If the file cannot be loaded, for example because it is still being written, the current display is retained and the viewer tries again the next time the file is updated. The current page, zoom level, and scroll position are preserved.

### Multipage images and animations

For multipage TIFFs and animated images such as GIF, APNG, and WebP, you can use “Previous page” and “Next page” to view individual frames (they do not play automatically).<br>
Click the “Page list” button on the toolbar to display a list of pages and go directly to the one you select.

### Images with layers

Images with layers, such as PSD, PSP, OpenRaster, Krita, CLIP STUDIO, and GIMP files, are displayed as a single composite image. There is no page navigation.<br>
The layer panel on the right lists layers from the bottom up. Each row has the form “Opacity Layer name Blend mode”, and layers within a group are named “Group name::Layer name”.

- **Click** the visibility icon at the left edge of a row to show or hide that layer and recomposite the image. Recompositing may take a little time.
- **Drag** the boundary of the panel to change its width.
- For images with layers, the “Page list” button on the toolbar opens and closes the layer panel.

Compositing reflects opacity, blend modes, and clipping. Saving and copying use the composite as it is currently displayed.<br>
Showing or hiding layers in the layer panel is a display setting and does not change the image file.
