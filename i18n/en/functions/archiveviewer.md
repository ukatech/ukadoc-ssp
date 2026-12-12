# Archive viewer

This viewer window lets you browse and extract the contents of archive files such as ZIP files, much like in Explorer.<br>
You don't need to extract an archive just to view its contents, and you can drag and drop only the files you need to extract them. You can open multiple archives in tabs and switch between them.

You can also collect files and folders on your computer to create (compress) a new archive.

## Supported archive formats

The main supported archive formats are listed below.<br>
A ○ in the “Create” column means you can also create new archives in that format with this viewer. Other formats can only be viewed and extracted.

| Format | Extension | Create | Notes |
|---|---|---|---|
| ZIP | .zip / .zipx | ○ | Supports password protection (ZipCrypto / AES-128・192・256). |
| NAR | .nar | − | An archive for distributing ghosts and other content. Its contents are in ZIP format. |
| 7-Zip | .7z | ○ | Supports passwords (AES-256) and header encryption, which also hides file names. |
| LZH | .lzh / .lha | − | A format that has long been used in Japan. |
| CAB | .cab | − | Windows Cabinet. Split (multi-volume) archives are also recognized. |
| Self-extracting archive | .exe | − | Finds and opens archives embedded in executable files. |
| TAR | .tar / .tgz / .txz / .tbz2 / .tlz / .tzst and others | − | A UNIX archive format. Archives combined with the compression methods below can also be opened directly. |
| Single-file compression | .gz / .bz2 / .xz / .lzma / .zst / .br / .Z | − | gzip / bzip2 / XZ / LZMA / Zstandard / Brotli / UNIX compress. Opens as an archive containing only 1 file. |
| cpio | .cpio | − | UNIX cpio archives (newc / crc / odc / old binary). |
| ar / Debian package | .deb / .udeb | − | These are ar archives. |
| RPM package | .rpm | − | Red Hat-family packages. |
| CD/DVD image | .iso | − | ISO9660 / Joliet / Rock Ridge / UDF. You can extract the files inside. |
| Disk image | .img | − | FAT12 / FAT16 / FAT32 floppy disk images and others. |
| Email | .eml | − | RFC 5322 email. Lists `header.txt` containing all headers, `message.txt` and `message.html` containing the message body, and any attachments. |
| TNEF | winmail.dat | − | The winmail.dat file Outlook attaches to email. Lists attachments and message body files such as `message.txt` and `message.rtf`. |

!!! tip "ヒント"

    Formats are identified primarily by **file contents**, not extensions. You can open archives whose extensions have been changed, or that have no extension at all.<br>
    Combinations such as a compressed image in `.iso.gz` are also identified automatically by their contents.<br>
    Formats such as `.eml` and `.br`, which cannot be identified by their contents, are identified by their extensions.

## How to open

You can open Archive viewer in any of the following ways. There is only one viewer window; if it is already open, it is brought to the front instead of opening a new one.

- **[Right-click menu](../howto/rclick.md) → “Utilities” → “Archive viewer”**<br>
  Opens the viewer in an empty state, with nothing loaded.<br>
  ⇒ See also the [Utilities menu](index.md) page.
- **Drag and drop an archive file onto a ghost**<br>
  If you drop a file whose extension identifies it as an archive, such as a ZIP or 7z file, onto a ghost, it opens in this viewer without consulting the ghost.<br>
  However, if it can be installed as a NAR, installation starts instead of opening the viewer. If the extension does not identify the file as an archive and the ghost does not respond, its contents are checked and it opens in the same way.<br>
  The viewer does not open if the file cannot be read as an archive.
- **Drag and drop an archive file onto the viewer**<br>
  Dropping an archive file onto the open viewer adds it as a new tab. You can drop it anywhere in the window, including the title bar, tab row, or list.<br>
  If you drop multiple files at once, only those that can be opened as archives become tabs; the others are ignored. You can also use this method to view the contents of a NAR without installing it.
- **Sakura Script**<br>
  Use `\![open,archiveviewer,ファイル名]` to specify and open a file. If you omit the file name, the viewer opens empty.
- **From within Archive viewer or from SSP messenger**<br>
  Double-click an archive inside Archive viewer to open it in a new tab. Double-clicking an archive in the attachment list in [SSP messenger](sspim/sendto.md) also opens it in this viewer.

When you open a specified file, the `OnArchiveViewerOpen` event is sent to the ghost.

If you open an archive that is already open, its existing tab is selected instead of creating a new one.<br>
Even if you close the last tab, the window remains open and empty. Use the × button at the top right to close the window.

## Window layout

![Archive viewer window layout (diagram)](../assets/screenshots/functions/archiveviewer/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. Toolbar**<br>
  Buttons for frequently used actions. They correspond to menu items, and hovering over a button shows its function. Buttons for actions that are currently unavailable appear with a gray dotted outline.<br>
  The view button at the far right cycles through “Large icons → Small icons → List → Details” each time you press it. Its icon indicates the current view.
- **2. Tabs**<br>
  A tab appears for each open archive. Click a tab to switch the archive displayed.<br>
  The icon at the left of each tab distinguishes a browsing tab for viewing contents from a compression tab for creating a new archive.
- **3. List**<br>
  Displays the contents of the currently open folder in the archive. Folders appear first, followed by files, both in ascending name order. When you are inside a folder, a `..` row appears at the top. You can select multiple items.<br>
  In the “Details” view, the columns are Name, Size, Compressed, Method, and Update, in that order from left to right. Sizes are in KB. A `-` under Compressed means the compressed size of each individual file cannot be determined for that format (this occurs with formats such as 7-Zip and tar, which compress files together).<br>
  When there is empty space in the list, usage instructions appear faintly.
- **4. Items in red text**<br>
  These are items that could produce unexpected results if extracted. For details, see “[Warning display for suspicious items](#あやしい項目の警告表示)”.
- **5. Left side of status bar (current location)**<br>
  Shows the currently open folder in the archive. A progress bar appears at the far left during extraction or compression.
- **6. Center of status bar (format)**<br>
  Shows the archive's actual format. On a compression tab, it displays a message identifying the compression window.
- **7. Right end of status bar (item count)**<br>
  Shows the number of items in the currently open folder, such as “File count : 4”. `..` is not counted.
- **8. Menu**<br>
  You can perform all actions from “File”, “Edit”, and “View” (see below for details).

The title bar shows the full path of the open archive. On a compression tab, it shows the tab name (“New archive” before saving, or the saved file name afterward).

!!! tip "ヒント"

    The “actual archive format” displays the contents as read, such as `Zip/Deflate/AES-256`, `7Zip/LZMA2/AES-256/Encrypted Header`, `GZip/Tar`, or `UDF Image`. It is based on the contents rather than the extension, so for example, a file with an `.exe` extension is displayed as `Zip` if its contents are ZIP.

## Top menu

### File

- **New\[Ctrl - N\]**<br>
  Creates an empty archive creation tab. Collect the items you want to pack here, then save them as an archive.
- **Open...\[Ctrl - O\]**<br>
  Opens a file selection dialog and opens the selected archives in new tabs. You can select multiple files. Files that cannot be opened as archives are ignored.<br>
  If a tab already has the same archive open, that tab is selected.
- **Extract...**<br>
  Extracts **only the selected items** in the list to the specified folder. If you select a folder, its contents are also extracted.<br>
  The extracted folder hierarchy is relative to the currently open folder. This option is unavailable if no items are selected.
- **Extract all...**<br>
  Extracts the **entire contents** of the archive to the specified folder. This preserves the hierarchy starting from the top of the archive.
- **Add files...**<br>
  Adds files to the archive creation tab. You can select multiple files.
- **Add folder...**<br>
  Adds a folder and its contents, preserving their hierarchy, to the archive creation tab. The folder selection dialog only allows you to select one folder at a time, so use drag and drop to add multiple folders at once.
- **Save as archive...\[Ctrl - S\]**<br>
  Saves the collected items as a single archive file. The file extension determines the format (`.7z` for 7-Zip, ZIP otherwise).<br>
  You can set a password by checking “Set archive extraction password” in the save dialog (see below).

!!! tip "ヒント"

    “Extract” and “Extract all” are available only in browsing tabs. “Add files”, “Add folder”, and “Save as archive” are available only in archive creation tabs. They are grayed out in tabs where they cannot be used.<br>
    The extraction destination folder is remembered and offered as the default the next time you extract files.

### Edit

- **Remove from list\[Del\]**<br>
  Removes the selected items from the list of items to be packed. If you select a folder, its contents are also removed. This option is available only in archive creation tabs.<br>
  Items are removed only from the list; the original files are not deleted.
- **Select all\[Ctrl - A\]**<br>
  Selects all items in the currently open folder.

### View

- **Large icons / Small icons / List / Details**<br>
  Changes how the list is displayed (the default is “Details”). These are the same view options as in Explorer.<br>
  This setting applies to all tabs and is retained the next time you start the viewer.

## Mouse and keyboard operations

- **Double-click a folder**<br>
  Opens that folder. To go back up, double-click `..` at the top of the list.
- **Double-click a file**<br>
  Extracts the file to a temporary location and opens it using the same default action as when it is dropped onto a ghost. The ghost is not consulted.<br>
  Images open in the [Picture viewer](pictureviewer.md), audio and video open in the media player, and archives open in a new tab in this viewer. Other files open according to their Windows file associations. If no ghost is visible, only archives can be opened.<br>
  This is useful when you want to check the contents of an archive without extracting it. In an archive creation tab, the original files that were added are opened directly without being extracted.
- **Drag items to Explorer**<br>
  You can extract selected files and folders by dragging them directly to a folder in Windows Explorer or to the desktop. You can drag multiple selected items at once. Folders are extracted with their contents and hierarchy intact.<br>
  Items are extracted directly to the drop destination rather than being extracted elsewhere and then copied.<br>
  Extraction proceeds after you drop the items, so the mouse is released immediately even for large archives, and you can continue using the viewer while you wait.<br>
  Even for a password-protected archive, you will not be prompted again if you already entered the password when opening it.<br>
  You cannot extract items by dragging them from an archive creation tab.
- **Drag and drop onto the viewer**<br>
  Dropping an archive file opens it in a new tab. However, **while an archive creation tab is displayed**, dropped files and folders are added as items to be packed.<br>
  You cannot drag items from the viewer and drop them back onto the same viewer.
- **Tabs**<br>
  You can close a tab by middle-clicking it, clicking its “×” button, or selecting “Close” from its right-click menu.

The main keyboard shortcuts are as follows.

| Key | Function |
|---|---|
| Ctrl - N | New (archive creation tab) |
| Ctrl - O | Open archive |
| Ctrl - A | Select all |
| Ctrl - S | Save as archive |
| Delete | Remove from items to be packed (archive creation tab only) |
| Ctrl - W | Close tab |
| Ctrl - Tab | Switch to next tab |
| Ctrl - Shift - Tab | Switch to previous tab |

## Feature details

### Opening password-protected archives

When you try to open a password-protected archive, you will be prompted for the password. Once you enter it correctly, you will not need to enter it again for that archive until you exit SSP. SSP remembers up to 8 recently used archives; passwords are kept only in memory and are not written to a file.<br>
For 7-Zip archives with header encryption, a password is required even to list the file names.

### Large icon thumbnails

When you set the view to “Large icons,” images in the current folder are displayed as thumbnails.<br>
This applies to images of 32MB or less that can be read by SSP's built-in image engine. “Viewer only” formats in the [Picture viewer](pictureviewer.md) (such as HEIF and AVIF), as well as EXE and DLL files, are excluded and retain their usual icons.<br>
Thumbnails are generated together each time you open a folder. A progress bar appears at the left end of the status bar while they are being generated.

### Creating an archive

Select “New” to open a compression tab, then add files and folders by dragging and dropping them or using “Add files” and “Add folder.” Folders are added with their internal hierarchy intact.<br>
While gathering items, you can double-click a folder to navigate into it. Items added there will be placed at the same level in the archive.<br>
If you add an item with the same name again, it replaces the old one.

When you have finished gathering items, export the archive using “Save as archive.” The save dialog offers ZIP and 7-Zip formats. After saving, the compression tab remains open and is renamed to match the saved file. You can add more items and save it again under a different name. To view the contents of a saved archive, use “Open” to open it in a separate tab.<br>
A sound plays if some files fail to be processed. Successfully processed files remain in the exported archive.

### Setting a password when compressing

Select “Set archive extraction password” in the save dialog to open a dialog where you can choose a password. The checkbox is cleared if you cancel or leave the password empty.

- **Enter password**<br>
  Enter a password of your choice. The characters you enter are masked.
- **Generate password**<br>
  Automatically generate a random password. You can specify the character types (lowercase letters, uppercase letters, numbers, and symbols) and the length (4 to 64 characters, with a default of 16). Select at least one character type.<br>
  The generated password is displayed without masking so you can make a note of it.

!!! tip "ヒント"

    If you forget the password, you will not be able to extract the contents. Be sure to make a note of any generated password.<br>
    Password-protected ZIP archives are encrypted with AES. ZIP does not hide file names.<br>
    For `.7z` output, the file list is encrypted in addition to the contents (header encryption).

### Warnings for suspicious items

If an archive contains items that could produce unexpected results when extracted, their names are displayed in **red text**.<br>
If a folder contains such an item, the folder name also turns red, so you can notice it without browsing through the hierarchy. This check is not performed in compression tabs.

Items are displayed in red if they meet any of the following conditions.

| Type | Description |
|---|---|
| Abnormal compression ratio | Items whose extracted size is 200 times or more their compressed size (so-called “zip bombs”). Only items with an extracted size of at least 1MB are checked. |
| Excessively large | Individual files of 64GB or more. |
| Suspicious path | Names that attempt to write outside the archive (containing `..`, starting with a drive name, etc.). SSP automatically neutralizes them, but they may indicate a questionable archive source. |
| Duplicate names | Files with the same name that differ only in capitalization. When extracted, one silently overwrites the other. |
| Unusual date | Items with a modification date before 1980 or after 2100. Formats that do not store modification dates are not checked. |
| Special items | Items that are not regular files or folders, such as symbolic links and devices. No actual objects are created for them during extraction. |
| Disguised extension | Items whose names contain special control characters that make the displayed extension look different from the actual one. |

!!! tip "ヒント"

    Red text is only a warning; it does not stop extraction.<br>
    SSP automatically neutralizes items that attempt to write outside the archive and skips special items such as links and devices without creating them. Extracting red items will not damage anything outside the archive.

### Extracting large archives

A progress bar appears at the left end of the status bar during extraction and compression. It disappears automatically when processing finishes.<br>
During extraction or compression, this window does not accept input until the operation finishes. However, when extracting by dragging to Explorer, you can continue using the window while extraction proceeds after the drop.
