# Archive viewer

This viewer window lets you list and extract the contents of archive files such as zip files, much like in Explorer.<br>
You don't need to extract an archive just to view its contents, and you can drag and drop only the files you need to extract them. You can open multiple archives in tabs and switch between them.

You can also collect files and folders on your computer to create (compress) a new archive.

## Supported archive formats

The main supported archive formats are listed below.<br>
For formats marked ○ in the Create column, you can also create new archives in this viewer. Other formats can only be viewed and extracted.

| Format | Extension | Create | Notes |
|---|---|---|---|
| ZIP | .zip / .zipx | ○ | Password protection is also supported (ZipCrypto / AES-128, 192, 256). |
| NAR | .nar | − | An archive for distributing ghosts and other content. Its contents are in ZIP format. |
| 7-Zip | .7z | ○ | Supports passwords (AES-256) and header encryption, which also hides file names. |
| LZH | .lzh / .lha | − | A format that has long been used in Japan. |
| CAB | .cab | − | Windows Cabinet. Split (multi-volume) archives are also recognized. |
| Self-extracting archive | .exe | − | Finds and opens an archive embedded in an executable file. |
| TAR | .tar / .tgz / .txz / .tbz2 / .tlz / .tzst and others | − | A UNIX archive format. Archives combined with the compression methods below can also be opened directly. |
| Single compressed file | .gz / .bz2 / .xz / .lzma / .zst / .br / .Z | − | gzip / bzip2 / XZ / LZMA / Zstandard / Brotli / UNIX compress. Opens as an archive containing a single file. |
| cpio | .cpio | − | UNIX cpio archives (newc / crc / odc / old binary). |
| ar / Debian package | .deb / .udeb | − | These are ar archives. |
| RPM package | .rpm | − | A package format used by Red Hat-based systems. |
| CD/DVD image | .iso | − | ISO9660 / Joliet / Rock Ridge / UDF. You can extract the files inside. |
| Disk image | .img | − | Includes FAT12 / FAT16 / FAT32 floppy disk images. |
| Email | .eml | − | RFC 5322 email. Lists `header.txt` containing all headers, `message.txt` and `message.html` containing the message body, and attachments. |
| TNEF | winmail.dat | − | The winmail.dat file Outlook attaches to email. Lists attachments and `message.txt` or `message.rtf` containing the message body. |

!!! tip "ヒント"

    Formats are identified mainly by **file contents**, not extensions. You can open archives whose extensions have been changed or that have no extension.<br>
    Combinations such as `.iso.gz`, where an image is further compressed, are also identified automatically from their contents.<br>
    Formats such as `.eml` and `.br`, which cannot be identified by their contents, are identified by their extensions.

## How to open it

You can open the Archive viewer in any of the following ways. Only one window is used; if it is already open, it is brought to the front instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → Features → Archive viewer**<br>
  Opens the viewer empty, with nothing loaded.<br>
  ⇒ See also the [Features menu](index.md) page.
- **Drag and drop an archive file onto a ghost**<br>
  If you drop a file whose extension identifies it as an archive, such as zip or 7z, onto a ghost, it opens in this viewer without consulting the ghost.<br>
  However, files that can be installed as NARs will start installing instead of opening in this viewer. If a file's extension does not identify it as an archive and the ghost does not respond, its contents are checked and it opens in the same way.<br>
  The viewer does not open if the file cannot be loaded as an archive.
- **Drag and drop archive files onto the viewer**<br>
  Drop archive files onto the open viewer to open them in new tabs. You can drop them anywhere in the window, including the title bar, tab row, or list.<br>
  If you drop multiple files at once, only those that can be opened as archives become tabs; the rest are ignored. This method also lets you view NAR contents without installing them.
- **Sakura Script**<br>
  Use `\![open,archiveviewer,ファイル名]` to open a specified file. Omit the file name to open the viewer empty.
- **From within the Archive viewer or SSP messenger**<br>
  Double-click an archive inside the Archive viewer to open it in a new tab. Double-clicking an archive in the [SSP messenger](sspim/sendto.md) attachment list also opens it in this viewer.

When you open a specified file, the ghost receives the `OnArchiveViewerOpen` event.

If you open an archive that is already open, its tab is selected instead of creating a new one.<br>
Even when you close the last tab, the window remains open and empty. Use the × button in the upper-right corner to close the window.

## Window layout

![Archive viewer window layout (diagram)](../assets/screenshots/functions/archiveviewer/window.svg)

The diagram above illustrates the window layout; details may differ from the actual window.

- **1. Toolbar**<br>
  This contains buttons for frequently used actions. Each corresponds to a menu item, and its function appears when you hover over it. Buttons for actions that are currently unavailable are shown as gray dotted outlines.<br>
  The view toggle button on the far right cycles through Large icons→Small icons→List→Details each time you press it. Its icon indicates the current view.
- **2. Tabs**<br>
  A tab appears for each open archive. Click a tab to switch the displayed archive.<br>
  The icon at the left edge of each tab shows whether it is a browsing tab for viewing contents or a compression tab for creating a new archive.
- **3. List**<br>
  This displays the contents of the currently open folder in the archive. Folders appear before files, and both are sorted by name in ascending order. When inside a folder, a `..` row appears at the top. You can select multiple items.<br>
  In Details view, the columns are Name, Size, Compressed (compressed size), Method (compression method), and Update (date and time of update), from left to right. Sizes are in KB. A `-` in Compressed means that the compressed size of each individual file cannot be determined for that format (as with formats such as 7-Zip and tar, which compress files together).<br>
  When there is space in the list, faint instructions are displayed.
- **4. Items in red text**<br>
  These items may produce unexpected results when extracted. See [Suspicious item warnings](#あやしい項目の警告表示) for details.
- **5. Left side of the status bar (current location)**<br>
  This shows the currently open folder in the archive. A progress bar appears at the far left during extraction or compression.
- **6. Center of the status bar (format)**<br>
  This shows the actual archive format. On a compression tab, it shows a message indicating that this is a compression window.
- **7. Right end of the status bar (item count)**<br>
  This shows the number of items in the currently open folder, such as "File count : 4". `..` is not counted.
- **8. Menu**<br>
  You can perform all actions from File, Edit, and View (see below for details).

The title bar shows the full path of the open archive. On a compression tab, it shows the tab name ("New archive" before saving, and the saved file's name afterward).

!!! tip "ヒント"

    The actual archive format shows the detected contents, such as `Zip/Deflate/AES-256`, `7Zip/LZMA2/AES-256/Encrypted Header`, `GZip/Tar`, or `UDF Image`. It is based on the contents rather than the extension, so, for example, a file with the `.exe` extension is shown as `Zip` if its contents are ZIP.

## Top menu

### File

- **New\[Ctrl - N\]**<br>
  Creates an empty archive creation tab. Collect the items you want to pack here, then save them as an archive.
- **Open...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected archives in new tabs. You can select multiple files. Files that cannot be opened as archives are ignored.<br>
  If a tab already has the same archive open, that tab is selected instead.
- **Extract...**<br>
  Extracts **only the selected items** in the list to the specified folder. If you select a folder, its contents are extracted too.<br>
  Items are extracted with paths relative to the currently open folder. This option is unavailable if no items are selected.
- **Extract all...**<br>
  Extracts **the entire contents** of the archive to the specified folder. The folder structure is preserved starting from the root of the archive.
- **Add files...**<br>
  Adds files to the archive creation tab. You can select multiple files.
- **Add folder...**<br>
  Adds a folder and its entire contents to the archive creation tab, preserving the folder structure. The folder selection dialog only lets you select one folder at a time, so use drag and drop to add multiple folders at once.
- **Save as archive...\[Ctrl - S\]**<br>
  Saves the collected items as a single archive file. The file extension determines the format (`.7z` for 7-Zip, ZIP otherwise).<br>
  You can password-protect the archive by checking "Set archive extraction password" in the save dialog (see below).

!!! tip "ヒント"

    "Extract" and "Extract all" are available only in archive browsing tabs. "Add files", "Add folder", and "Save as archive" are available only in archive creation tabs. Options that are unavailable for the current tab are grayed out.<br>
    The destination folder is remembered and offered as the default the next time you extract.

### Edit

- **Remove from list\[Del\]**<br>
  Removes the selected items from the list of items to be packed. If you select a folder, its contents are removed too. This option is available only in archive creation tabs.<br>
  Items are removed only from the list; the original files are not deleted.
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
  Extracts the file as a temporary file and opens it using the same default behavior as when a file is dropped onto a ghost. The ghost is not consulted.<br>
  Images open in the [Picture viewer](pictureviewer.md), audio and video open in the media player, and archives open in a new tab in this viewer. Other files open using Windows file associations. If no ghost is visible, only archives can be opened.<br>
  This is useful for checking an archive's contents without extracting it. In archive creation tabs, the original added files are opened directly without extraction.
- **Drag items to Explorer**<br>
  Drag selected files and folders directly to a folder in Windows Explorer or to the desktop to extract them. You can drag multiple selected items at once. Folders are extracted with their contents and structure intact.<br>
  Items are extracted directly to the drop destination, rather than being extracted elsewhere and then copied.<br>
  Extraction proceeds after you drop the items, so the mouse is released immediately even for large archives, and you can continue using the viewer while you wait.<br>
  For password-protected archives, you will not be prompted again if you already entered the password when opening the archive.<br>
  You cannot extract items by dragging them from an archive creation tab.
- **Drag and drop onto the viewer**<br>
  Dropping an archive file opens it in a new tab. However, **while an archive creation tab is displayed**, dropped files and folders are added to the list of items to be packed.<br>
  You cannot drag items from the viewer and drop them back into the same viewer.
- **Tabs**<br>
  You can close a tab by middle-clicking it, clicking its "×" button, or right-clicking it and selecting "Close".

The main keyboard shortcuts are listed below.

| Key | Function |
|---|---|
| Ctrl - N | New (archive creation tab) |
| Ctrl - O | Open archive |
| Ctrl - A | Select all |
| Ctrl - S | Save as archive |
| Delete | Remove from list of items to pack (archive creation tabs only) |
| Ctrl - W | Close tab |
| Ctrl - Tab | Switch to next tab |
| Ctrl - Shift - Tab | Switch to previous tab |

## Feature details

### Opening password-protected archives

When you try to open a password-protected archive, you will be prompted for the password. Once you enter it correctly, you won't need to enter it again for that archive until you exit SSP. SSP remembers passwords for up to 8 recently used archives. Passwords are kept only in memory and are never written to a file.<br>
For 7-Zip archives with "header encryption" enabled, the password is needed even to display the list of file names.

### Large icon thumbnails

When the view is set to "Large icons", images in the current folder are displayed as thumbnails.<br>
This applies to images of 32MB or less that SSP's built-in image engine can read. [Picture viewer](pictureviewer.md) "Viewer only" formats (such as HEIF and AVIF), as well as EXE and DLL files, are excluded and retain their usual icons.<br>
Thumbnails are generated together each time you open a folder. While they are being generated, a progress bar appears at the left end of the status bar.

### Creating an archive

Select "New" to open a compression tab, then collect files and folders there by dragging and dropping them or using "Add files" and "Add folder". Folders are added with their internal hierarchy intact.<br>
While collecting items, you can double-click a folder to enter it. Anything you add while inside that folder will be placed at the same level in the archive.<br>
If you add an item with the same name again, it replaces the old one.

When you have finished collecting items, use "Save as archive" to create the archive. You can choose ZIP or 7-Zip in the save dialog. After saving, the compression tab remains open, and its name changes to the saved file name. You can continue adding items and save it again under a different name. To view the contents of a saved archive, use "Open" to open it in a separate tab.<br>
A sound plays if some files fail to be added. Successfully processed files remain in the saved archive.

### Setting a password when compressing

Select "Set archive extraction password" in the save dialog to open a dialog where you can set a password. If you cancel or leave the password empty, the checkbox is cleared.

- **Enter password**<br>
  Enter a password of your choice. The characters you enter are masked.
- **Generate password**<br>
  Automatically generate a random password. You can specify the types of characters to use (lowercase letters, uppercase letters, numbers, and symbols) and the length (4 to 64 characters, with a default of 16). Select at least 1 character type.<br>
  The generated password is displayed without masking so you can record it.

!!! tip "ヒント"

    If you forget the password, you won't be able to extract the contents. Be sure to record generated passwords.<br>
    Password-protected ZIP archives are encrypted using AES. ZIP does not support hiding file names.<br>
    For `.7z` output, the file name list is encrypted along with the contents (header encryption).

### Warnings for suspicious items

If an archive contains items that could produce unexpected results when extracted, their names are displayed in **red text**.<br>
If a folder contains such items, its name also turns red, so you can notice them without opening every level of the hierarchy. This check is not performed in compression tabs.

Items are displayed in red if they meet any of the following conditions.

| Type | Description |
|---|---|
| Abnormal compression ratio | Items whose extracted size is 200 times or more their compressed size (a so-called "zip bomb"). Only items with an extracted size of 1MB or more are checked. |
| Excessively large | Individual files of 64GB or more. |
| Suspicious path | Names that attempt to write outside the archive (containing `..`, starting with a drive name, etc.). SSP automatically neutralizes them, but they may indicate an untrustworthy archive. |
| Duplicate names | Files that have the same name as another file except for differences in letter case. When extracted, one silently overwrites the other. |
| Unusual date | Items with a modification date before 1980 or after 2100. Formats that do not store modification dates are not checked. |
| Special items | Items that are not ordinary files or folders, such as symbolic links and devices. They are not created during extraction. |
| Disguised extension | Names containing special control characters that make the displayed extension appear different from the actual one. |

!!! tip "ヒント"

    Red text is only a warning; it does not prevent extraction.<br>
    SSP automatically neutralizes items that attempt to write outside the archive and skips special items such as links and devices without creating them. Extracting red items will not damage anything outside the archive.

### Extracting large archives

A progress bar appears at the left end of the status bar during extraction or compression. It disappears automatically when processing finishes.<br>
You cannot use this window while extraction or compression is in progress. However, when extracting by dragging items to Explorer, you can still use the window while extraction continues after you drop them.
