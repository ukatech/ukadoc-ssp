# Utilities menu

The submenu opened from "Utilities" in the right-click menu is called the Utilities menu.<br>
It brings together tools included with SSP, such as Calendar, SSP messenger, and Explorer, along with commands to check for SSP updates, open files and folders, reload ghosts, and bring ghosts back from off-screen.

The Utilities menu is available only in the [right-click menu](../howto/rclick.md) on the Sakura side (the main character). It does not appear in the menu on the Unyu side (the secondary character).<br>
If the shell is off-screen, you can open the same menu by **right-clicking** the ghost's icon in the task tray.

## List of items

Items are listed in menu order. Shortcut keys work without opening the Utilities menu (see [Shortcut list](shortcut.md) for the complete list).<br>
Items marked <strong>【開発】</strong> appear only when "Enable developer features" is on in Preferences under "[General](../config/ippan.md)".

| Item | Shortcut key | Description |
|---|---|---|
| [Calendar](#カレンダー) | Ctrl - D | Opens or closes the schedule management tool. |
| [SSP messenger](#sspメッセンジャ) | Ctrl - M | Opens the messenger. |
| [NTP time sync](#時刻合わせ) | None | Synchronizes the computer's clock with an external server. |
| [Explorer](#エクスプローラ) | Ctrl - E | Manages ghosts, balloons, shells, and more. |
| [Picture viewer](#画像ビューワ) | None | Displays images and provides basic editing. |
| [Archive viewer](#アーカイブビューワ) | None | Lists, extracts, and creates archive files. |
| [Backlog / speech history](#バックログ) | Ctrl - B | Lets you review past conversations. |
| [Check for SSP updates](#本体更新をチェック) | None | Checks immediately for SSP updates. |
| [Speech recognition](#音声認識) | None | Opens or closes the voice control palette. |
| [Voice synthesis](#音声合成) | None | Toggles whether balloon speech is read aloud. |
| [Address bar](#アドレスバー) | Ctrl - Shift - U | Downloads and installs a file from a URL. |
| [Open file](#ファイルを開く) | Ctrl - O | Opens a file selected in a dialog as if it had been dropped onto SSP. |
| [Select folder](#フォルダを選択する) | Ctrl - F | Opens a folder selected in a dialog as if it had been dropped onto SSP. |
| Script log **【開発】** | Ctrl - L | Displays a history of executed scripts and errors. |
| Development palette **【開発】** | Ctrl - Shift - D | Opens a palette of development settings for each ghost. |
| [Release ghost cache](#ゴーストキャッシュ開放) | None | Releases the ghost cache from memory. |
| [Clean up / update FMO](#fmoの整理更新) | None | Cleans up information used for integration with other applications. |
| [Reload runtime information](#動作情報再読み込み) | None | Reloads files for ghosts, balloons, and more. |
| [Reload ghost](#ゴースト再読み込み) | None | Reloads the running ghost. |
| Force exit restricted mode **【開発】** | None | Forcibly ends restricted mode. |
| [Keep temporarily started ghost](#一時起動ゴーストを保持) | Ctrl - K | Changes a temporarily started ghost to a normally running state. |
| [Reset shell position](#シェル位置初期化) | Ctrl - Shift - F12 | Returns the ghost to its initial display position. |
| [Reset balloon position](#バルーン位置初期化) | Ctrl - Shift - F10 | Returns the balloon to its default display position. |
| [Close balloon](#バルーンを消す) | Ctrl - Shift - Del | Closes the open balloon. |

!!! tip "ヒント"

    The <strong>【開発】</strong> items (Script log, Development palette, and Force exit restricted mode) are not covered in detail on this page.<br>
    For the menu and its features when developer features are enabled, see [Developer help](../dev/index.md).

## Item names and availability

### Item names changed by ghosts

The names of Utilities menu items may differ depending on the ghost (their positions do not change).<br>
Ghosts can use SHIORI resources to change item names (such as `calendarbutton.caption`; the name of the entire menu is `utilityrootbutton.caption`) or make items unavailable.

If you find this confusing, turn on "Do not use ghost-defined menus" under "[Ghost (1)](../config/ghost.md)" in Preferences. This ignores the ghost's settings and displays the menu with standard item names and availability.

### When items are grayed out

Depending on the ghost's state, some items may be unavailable as described below. This is not a malfunction.

- **When you open the menu of a ghost temporarily started via SSTP or similar means (the same applies while SSP is running from a CD-ROM drive)**<br>
  "Calendar", "SSP messenger", and "NTP time sync" are unavailable, as is "Development palette" if developer features are enabled.<br>
  To change the ghost to a normally running state, use "Keep temporarily started ghost".
- **While the ghost is minimized or is not accepting input (restricted mode)**<br>
  In addition to the above, "Address bar", "Check for SSP updates", and "Reload ghost" are unavailable.
- **Other cases**<br>
  "SSP messenger" is unavailable while "Use IP Messenger compatibility mode" is off under "[IM](../config/im.md)" in Preferences.<br>
  "Keep temporarily started ghost" is available only for temporarily started ghosts.

## Description of each item

### Calendar

Launches the schedule management tool included with SSP.<br>
If the calendar is already open, selecting this item again closes it (the item is checked while it is open).<br>
Shortcut: Ctrl - D<br>
⇒ For details, see the [Calendar](calendar/index.md) page.

### SSP messenger

Launches the messenger feature included with SSP.<br>
To use it, enable "Use IP Messenger compatible mode" under [IM](../config/im.md) in Preferences (it is off by default).<br>
Shortcut: Ctrl - M<br>
⇒ For details, see the [SSP messenger](sspim/index.md) page.

### NTP time sync

Communicates with an external server to check your computer's clock and correct it if necessary.<br>
Recent operating systems appear to synchronize the clock automatically. Use this if you need to synchronize it manually or are using an older OS.

When selected, the ghost starts by saying it is contacting the server, then reports how far off the clock was once the result is available.<br>
If the connection fails, the ghost reports the failure.<br>
Whether the clock is actually changed depends on the ghost's response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires OS administrator privileges. If you do not have them, a confirmation dialog (UAC) may appear. "SSP Helper" in this dialog is a helper program included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can configure the server under [Connection (1)](../config/conn1.md) in Preferences. You can also configure automatic clock synchronization at regular intervals there. When performed automatically, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the permitted network connection times, a dialog may ask for permission to connect before proceeding.
- If the ghost is not accepting interruptions, selecting this item will only play a notification sound; synchronization will not run.
- Depending on your environment, this may be unavailable or have no effect.

### Explorer

Launches Explorer, where you can manage ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut: Ctrl - E<br>
⇒ For details, see the [Explorer](explorer/index.md) page.

### Picture viewer

Launches a viewer for displaying and making simple edits to image files.<br>
⇒ For details, see the [Picture viewer](pictureviewer.md) page.

### Archive viewer

Launches a viewer for listing and extracting archive contents or creating new archives.<br>
When launched, no archive is open yet. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the [Archive viewer](archiveviewer.md) page.

### Backlog

Displays the Backlog (speech history), where you can review past conversations if you missed what was said.<br>
The item is named "Backlog/Speech history" in the menu.<br>
Shortcut: Ctrl - B<br>
⇒ For details, see the [Backlog](backlog.md) page.

### Check for SSP updates

Immediately checks whether an SSP update is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select "Yes" to proceed.
- If SSP is already up to date or the check fails, a dialog will inform you.

For more about SSP updates, see the [Updating SSP](../howto/verup.md) page.

### Speech recognition

This is a command-based speech recognition feature that responds to specific phrases. Select it to open the speech recognition palette. Select it again to close the palette.<br>
⇒ For details, see the [Speech recognition](speech-recognition.md) page.<br>
You can configure it under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Speaks the text displayed in the balloon using voice synthesis.<br>
Each time you select this item, it toggles on or off, and the item is checked while it is on. The on/off state is retained the next time SSP starts.<br>
⇒ For details, see the [Voice synthesis](speech-synthesis.md) page.<br>
You can select the voice and configure its speed, volume, and other settings under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address entry box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as installing by **dragging and dropping** a link from your browser.<br>
Use this when dragging and dropping a link does not work properly because of browser behavior or other issues.<br>
Shortcut: Ctrl - Shift - U

### Open file

Opens a file selection dialog and attempts to open the selected file in SSP. You can select one file at a time.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation will begin).<br>
Use this when drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut key: Ctrl - O

### Select folder

Opens a folder selection dialog and attempts to open the selected folder in SSP. You can select one folder at a time.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this when drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut key: Ctrl - F

### Clear ghost cache

Clears the ghost cache from memory. This also cleans up the memory used by SSP.<br>
The cache is managed automatically, so you normally do not need to use this.<br>
Use it if memory consumption becomes high after switching between many ghosts over a long period, for example.<br>
The next time a cleared ghost is launched, it will not benefit from the cache and will take a little longer to start.

!!! tip "ヒント"

    When multiple ghosts are running and some are switched or closed, the ghost cache keeps their information in memory for a certain period to save time when restarting them.<br>
    You can configure this under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up/update FMO

Cleans up and updates SSP information used for integration with other applications. Invalid information is removed, and the remaining information is updated to reflect what is currently running.<br>
You generally do not need to use this when running SSP on its own.<br>
If you are using SSP alongside another application that uses SSTP communication, this may resolve problems such as SSTP messages not being delivered correctly.

### Reload runtime information

Reloads files for ghosts, shells, balloons, headlines, plugins, Calendar skins, and Schedule sensors. The shell reloaded is the one belonging to the ghost whose menu is open. It also rebuilds the menus for all running ghosts.<br>
Use this to apply changes after directly moving or deleting files while SSP is running.<br>
This serves the same purpose as performing File → Reload for every type in [Explorer](explorer/index.md).

### Reload ghost

Reloads the running ghost. This is the same as selecting the currently running ghost again from the Change ghost menu.<br>
Use this to apply changes after directly editing the ghost's files, for example.

### Keep temporarily launched ghost

Fully loads a ghost that was launched temporarily by an SSTP request or similar instruction, keeping it running.<br>
The ghost then enters the same state as when launched normally, starts its startup talk, and makes its menu functions available.<br>
This item can only be selected for a temporarily launched ghost.<br>
Shortcut key: Ctrl - K

### Reset shell position

Returns all characters of the ghost whose menu is open, including the main and secondary characters, to their initial launch positions.<br>
This may bring a ghost back if it has moved off-screen.<br>
If windows such as developer palettes are open, they are also reopened at their initial positions.<br>
Shortcut key: Ctrl - Shift - F12

If the ghost responds to the SHIORI event `OnResetWindowPos`, that response is executed. If it does not respond, SSP restores the positions using its standard behavior.

### Reset balloon position

Resets the balloon positions for the ghost whose menu is open. Balloons that have been dragged elsewhere return to their default positions relative to each character.<br>
This may bring a balloon back if it has moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons of all characters belonging to the ghost whose menu is open.<br>
You can also do this with the [shortcut key](shortcut.md) “Ctrl-Shift-Del”.<br>
However, balloons may not close while the ghost is talking, displaying choices, waiting for input, or in similar situations.

## Features not in the Utilities menu

The following features do not have entries in the Utilities menu.

- **Window mode**<br>
  Switch modes using the 3 Window mode items under Options in the right-click menu. ⇒ “[Window mode](windowmode.md)”
- **Shortcut keys**<br>
  These are assigned not only to items in the Utilities menu, but also to actions not listed in the menu. ⇒ “[Shortcut list](shortcut.md)”
- **Startup options**<br>
  Add these to ssp.exe to change how it starts. ⇒ “[Startup options list](option.md)”
- **MCP server support and other features**<br>
  These include integration with AI (LLMs) and experimental features. ⇒ “[Features not in the menu](other.md)”
