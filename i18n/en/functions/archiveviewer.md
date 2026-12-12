# Archive viewer

This viewer window lets you browse and extract the contents of archive files such as ZIP files, much like Explorer.<br>
You don't need to extract an archive just to view its contents, and you can drag and drop only the files you need. You can open multiple archives in tabs and switch between them.

You can also collect files and folders from your computer to create (compress) a new archive.

## Supported archive formats

The main supported archive formats are listed below.<br>
Formats marked ○ in the Create column can also be used to create new archives in this viewer. Other formats can only be browsed and extracted.

| Format | Extension | Create | Notes |
|---|---|---|---|
| ZIP | .zip / .zipx | ○ | Also supports password protection (ZipCrypto / AES-128, 192, 256). |
| NAR | .nar | − | An archive for distributing ghosts and other items. Its contents are in ZIP format. |
| 7-Zip | .7z | ○ | Supports passwords (AES-256) and header encryption, which also hides file names. |
| LZH | .lzh / .lha | − | A format that has long been used in Japan. |
| CAB | .cab | − | Windows cabinet files. Split (multi-volume) archives are also recognized. |
| Self-extracting archive | .exe | − | Finds and opens archives embedded in executable files. |
| TAR | .tar / .tgz / .txz / .tbz2 / .tlz / .tzst, etc. | − | A UNIX-style archive format. Archives combined with the compression methods below can also be opened directly. |
| Single-file compressed file | .gz / .bz2 / .xz / .lzma / .zst / .br / .Z | − | gzip / bzip2 / XZ / LZMA / Zstandard / Brotli / UNIX compress. Opens as an archive containing a single file. |
| cpio | .cpio | − | UNIX cpio archives (newc / crc / odc / old binary). |
| ar / Debian package | .deb / .udeb | − | These are ar archives. |
| RPM package | .rpm | − | Red Hat-style packages. |
| CD/DVD image | .iso | − | ISO9660 / Joliet / Rock Ridge / UDF. You can extract the files inside. |
| Disk image | .img | − | FAT12 / FAT16 / FAT32 floppy disk images, etc. |
| Email | .eml | − | RFC 5322 email. Lists `header.txt` with all headers, `message.txt` and `message.html` with the body, and any attachments. |
| TNEF | winmail.dat | − | The winmail.dat file Outlook attaches to email. Lists attachments and body files such as `message.txt` and `message.rtf`. |

!!! tip "ヒント"

    Formats are identified primarily by **file contents**, not extensions. You can open archives whose extensions have been changed, as well as archives without extensions.<br>
    Combinations such as `.iso.gz` (an image that has been further compressed) are also identified automatically by their contents.<br>
    Formats such as `.eml` and `.br`, which cannot be identified by their contents, are identified by their extensions.

## How to open

You can open the Archive viewer in any of the following ways. There is only one viewer window; if it is already open, it is brought to the front instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → “Functions” → “Archive viewer”**<br>
  Opens the viewer in an empty state.<br>
  ⇒ See also the [Functions](index.md) page.
- **Drag and drop an archive file onto a ghost**<br>
  Drop a file with an extension that identifies it as an archive, such as zip or 7z, onto a ghost to open it in this viewer without querying the ghost.<br>
  However, if it can be installed as a NAR, installation starts instead of opening the viewer. If a file's extension does not identify it as an archive and the ghost does not respond to it, its contents are checked and it opens in the same way.<br>
  The viewer does not open for files that cannot be loaded as archives.
- **Drag and drop an archive file onto the viewer**<br>
  Drop an archive file onto the open viewer to add it as a new tab. You can drop it anywhere in the window, including the title bar, tab row, or list.<br>
  If you drop multiple files at once, only those that can be opened as archives become tabs; the rest are ignored. This method also lets you view the contents of a NAR without installing it.
- **Sakura Script**<br>
  Use `\![open,archiveviewer,ファイル名]` to specify and open a file. If you omit the file name, the viewer opens empty.
- **From within the Archive viewer or from SSP messenger**<br>
  Double-click an archive inside the Archive viewer to open it in a new tab. Double-clicking an archive in the [SSP messenger](sspim/sendto.md) attachment list also opens it in this viewer.

When you open a specified file, the ghost receives an `OnArchiveViewerOpen` event.

If you open an archive that is already open, its tab is selected instead of creating a new one.<br>
Even if you close the last tab, the window remains open and empty. To close the window, use the × button in the upper-right corner.

## Window layout

![Archive viewer window layout (schematic)](../assets/screenshots/functions/archiveviewer/window.svg)

The diagram above shows the window layout schematically; some details differ from the actual window.

- **1. Toolbar**<br>
  This contains buttons for commonly used operations. Each corresponds to a menu item, and hovering over a button displays its function name. Buttons for operations that are currently unavailable are shown with gray dotted outlines.<br>
  Each press of the view toggle button at the far right cycles through “Large icons→Small icons→List→Details,” and its icon indicates the current view.
- **2. Tabs**<br>
  A tab appears for each open archive. Click a tab to switch the displayed archive.<br>
  The icon at the left end of each tab indicates whether it is a browsing tab for viewing contents or a compression tab for creating a new archive.
- **3. List**<br>
  Displays the contents of the currently open folder in the archive. Folders appear first, followed by files, with each group sorted by name in ascending order. When you are inside a folder, a `..` row appears at the top. You can select multiple items.<br>
  In the “Details” view, the columns are Name, Size, Compressed (compressed size), Method (compression method), and Update (date and time last updated), from left to right. Sizes are in KB. A `-` in the Compressed column means that the compressed size of each individual file cannot be determined for that format (as with formats that compress files together, such as 7-Zip and tar).<br>
  When there is empty space in the list, instructions are displayed faintly.
- **4. Items in red text**<br>
  These are items that may produce unexpected results when extracted. For details, see [Warning display for suspicious items](#あやしい項目の警告表示).
- **5. Left side of the status bar (current location)**<br>
  Shows the currently open folder within the archive. A progress bar appears at the far left while extraction or compression is in progress.
- **6. Center of the status bar (format)**<br>
  Shows the actual archive format. In a compression tab, it displays information about the compression window.
- **7. Right end of the status bar (item count)**<br>
  Shows the number of items in the currently open folder, such as “File count : 4”. `..` is not counted.
- **8. Menu**<br>
  All operations are available from “File,” “Edit,” and “View” (see below for details).

The title bar shows the full path of the open archive. In a compression tab, it shows the tab name (“New archive” before saving, and the saved file name afterward).

!!! tip "ヒント"

    The actual archive format is displayed based on the contents that were read, such as `Zip/Deflate/AES-256`, `7Zip/LZMA2/AES-256/Encrypted Header`, `GZip/Tar`, or `UDF Image`. Because this is based on the contents rather than the extension, a file with an `.exe` extension, for example, will show `Zip` if its contents are ZIP.

## Top menu

### File

- **New\[Ctrl - N\]**<br>
  Creates an empty "compression tab". Gather the items you want to pack here, then save them as an archive.
- **Open...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected archives in new tabs. You can select multiple files. Files that cannot be opened as archives are ignored.<br>
  If a tab already has the same archive open, that tab is selected.
- **Extract...**<br>
  Extracts **only the selected items** in the list to the specified folder. If you select a folder, its contents are extracted too.<br>
  Items are extracted using the folder hierarchy relative to the currently open folder. This option is unavailable when no items are selected.
- **Extract all...**<br>
  Extracts the **entire contents** of the archive to the specified folder. This preserves the folder hierarchy starting from the top of the archive.
- **Add files...**<br>
  Adds files to the compression tab. You can select multiple files.
- **Add folder...**<br>
  Adds a folder and its entire contents, including their hierarchy, to the compression tab. The folder selection dialog only allows you to select one folder at a time, so use drag and drop to add multiple folders at once.
- **Save as archive...\[Ctrl - S\]**<br>
  Saves the collected items as a single archive file. The file extension determines the format (`.7z` for 7-Zip, ZIP otherwise).<br>
  You can set a password by selecting "Set archive extraction password" in the save dialog (see below).

!!! tip "ヒント"

    "Extract" and "Extract all" are only available in viewing tabs. "Add files", "Add folder", and "Save as archive" are only available in compression tabs. They are grayed out in tabs where they are unavailable.<br>
    The destination folder is remembered and used as the default the next time you extract files.

### Edit

- **Remove from list\[Del\]**<br>
  Removes the selected items from the list of items to be packed. If you select a folder, its contents are removed too. This is only available in compression tabs.<br>
  Items are only removed from the list; the original files are not deleted.
- **Select all\[Ctrl - A\]**<br>
  Selects all items in the currently open folder.

### View

- **Large icons / Small icons / List / Details**<br>
  Changes how the list is displayed (the default is "Details"). These are the same view options as in Explorer.<br>
  This setting applies to all tabs and is retained the next time you start the viewer.

## Mouse and keyboard operations

- **Double-click a folder**<br>
  Opens that folder. To go back up, double-click `..` at the top of the list.
- **Double-click a file**<br>
  Extracts the file to a temporary file and opens it using the same default action as when it is dropped onto a ghost. The ghost is not consulted.<br>
  Images open in the [Picture viewer](pictureviewer.md), audio and video open in the media player, and archives open in a new tab in this viewer. Other files open using Windows file associations. If no ghost is displayed, only archives can be opened.<br>
  This is useful for checking an archive's contents without extracting it. In a compression tab, the original files are opened directly without being extracted.
- **Drag items to Explorer**<br>
  You can extract selected files and folders by dragging them directly to a Windows Explorer folder or the desktop. You can drag multiple selected items at once. Folders are extracted with their entire contents and hierarchy.<br>
  Items are extracted directly to the drop destination rather than being extracted elsewhere and then copied.<br>
  Extraction proceeds after you drop the items, so the mouse is released immediately even for large archives, and you can continue using the viewer while you wait.<br>
  For password-protected archives, you will not be asked to enter the password again if you already entered it when opening the archive.<br>
  You cannot drag items out of a compression tab.
- **Drag and drop onto the viewer**<br>
  Dropping an archive file opens it in a new tab. However, **while a compression tab is displayed**, dropped files and folders are added to the list of items to be packed.<br>
  You cannot drop items dragged from the viewer back into the same viewer.
- **Tabs**<br>
  You can close a tab by middle-clicking it, clicking its "×" button, or right-clicking it and selecting "Close".

The main keyboard shortcuts are as follows.

| Key | Function |
|---|---|
| Ctrl - N | New (compression tab) |
| Ctrl - O | Open archive |
| Ctrl - A | Select all |
| Ctrl - S | Save as archive |
| Delete | Remove from list of items to be packed (compression tab only) |
| Ctrl - W | Close tab |
| Ctrl - Tab | Switch to next tab |
| Ctrl - Shift - Tab | Switch to previous tab |

## Feature details

### Opening password-protected archives

When you try to open a password-protected archive, you will be prompted for its password. If it is correct, you will not need to enter it again for that archive until you exit SSP. SSP remembers passwords for up to 8 recently used archives. Passwords are kept only in memory and are not written to a file.<br>
For 7-Zip archives with header encryption, the password is needed to display the list of file names.

### Large icon thumbnails

When the view is set to “Large icons,” images in the currently open folder are displayed as thumbnails of their contents.<br>
This applies to images of 32MB or less that can be read by SSP's built-in image engine. Formats supported by the [Picture viewer](pictureviewer.md) only (such as HEIF and AVIF), as well as EXE and DLL files, are excluded and retain their usual icons.<br>
Thumbnails are generated together each time you open a folder. A progress bar appears at the left end of the status bar while they are being generated.

### Creating an archive

Select “New” to open a compression tab, then add files and folders by dragging and dropping them or by using “Add files” and “Add folder.” Folders are added with their internal hierarchy intact.<br>
While gathering items, you can double-click a folder to navigate into it. Items added there will be placed at the same level in the archive.<br>
If you add an item with the same name again, it replaces the older one.

When you have finished gathering items, select “Save as archive” to save them. You can choose ZIP or 7-Zip in the save dialog. The compression tab remains open after saving, and its name changes to the saved file name. You can add more items and save it again under a different name. To view the contents of a saved archive, use “Open” to open it in a separate tab.<br>
A sound plays if some files fail to save. Successfully processed files remain in the saved archive.

### Setting a password when compressing

Select “Set archive extraction password” in the save dialog to open a dialog where you can set a password. The checkbox is cleared if you cancel or leave the password empty.

- **Enter password**<br>
  Enter a password of your choice. The characters you enter are masked.
- **Generate password**<br>
  Automatically generate a random password. You can specify the types of characters to use (lowercase letters, uppercase letters, numbers, and symbols) and the length (4 to 64 characters, with a default of 16). Select at least 1 character type.<br>
  The generated password is displayed without masking so that you can record it.

!!! tip "ヒント"

    If you forget the password, you will no longer be able to extract the contents. Be sure to record generated passwords.<br>
    Password-protected ZIP archives are encrypted with AES. ZIP does not support hiding file names.<br>
    If the output is a `.7z` file, the list of file names is encrypted along with the contents (header encryption).

### Warnings for suspicious items

If an archive contains items that could have unexpected results when extracted, their names are displayed in **red text**.<br>
If a folder contains such items, its name also turns red, so you can notice them without navigating through the hierarchy. This check is not performed in compression tabs.

Items are displayed in red if they meet any of the following conditions.

| Type | Description |
|---|---|
| Abnormal compression ratio | An item whose extracted size is at least 200 times its compressed size (a so-called “zip bomb”). Only items with an extracted size of at least 1MB are checked. |
| Excessively large | A single file of 64GB or more. |
| Suspicious path | A name that attempts to write outside the archive (contains `..`, starts with a drive name, etc.). SSP automatically makes it safe, but it is a reason to question the archive's source. |
| Duplicate name | A file with the same name as another file except for differences in letter case. On extraction, one will silently overwrite the other. |
| Unusual date | A modification date earlier than 1980 or later than 2100. Formats that do not store modification dates are not checked. |
| Special item | An item that is not a normal file or folder, such as a symbolic link or device. No actual link or device is created during extraction. |
| Disguised extension | A name containing special control characters that make the displayed extension look different from the actual one. |

!!! tip "ヒント"

    Red text is only a warning; it does not prevent extraction.<br>
    SSP automatically makes items that attempt to write outside the archive safe, and skips special items such as links and devices without creating them. Extracting red items will not damage anything outside the archive.

### Extracting large archives

A progress bar appears at the left end of the status bar during extraction or compression. It disappears automatically when the operation is complete.<br>
The window cannot be operated during extraction or compression. However, when extracting by dragging to Explorer, you can still operate it while the files are being extracted after the drop.
