# Utilities menu

The submenu opened from “Utilities” in the right-click menu is called the Utilities menu.<br>
It brings together tools included with SSP, such as Calendar, SSP messenger, and Explorer, along with options for checking for SSP updates, opening files and folders, reloading ghosts, and bringing ghosts back onto the screen.

The Utilities menu is only available in the [right-click menu](../howto/rclick.md) on the Sakura side (main character). It does not appear in the menu on the Unyu side (sub-character).<br>
Even if the shell is off-screen, you can open the same menu by **right-clicking** the ghost’s icon in the system tray.

## List of items

Items are listed in menu order. Shortcut keys work without opening the Utilities menu (see the [shortcut list](shortcut.md) for the full list).<br>
Items marked <strong>【開発】</strong> appear only when “Enable developer features” is on in [General](../config/ippan.md) under Preferences.

| Item | Shortcut key | Description |
|---|---|---|
| [Calendar](#カレンダー) | Ctrl - D | Opens or closes the schedule management tool. |
| [SSP messenger](#sspメッセンジャ) | Ctrl - M | Opens the messenger. |
| [NTP time sync](#時刻合わせ) | None | Synchronizes the computer’s clock with an external server. |
| [Explorer](#エクスプローラ) | Ctrl - E | Manages ghosts, balloons, shells, and more. |
| [Picture viewer](#画像ビューワ) | None | Displays images and performs basic editing. |
| [Archive viewer](#アーカイブビューワ) | None | Lists and extracts the contents of archive files and creates new archives. |
| [Backlog / speech history](#バックログ) | Ctrl - B | Lets you review past conversations. |
| [Check for SSP updates](#本体更新をチェック) | None | Checks immediately for SSP updates. |
| [Speech recognition](#音声認識) | None | Opens or closes the palette for voice control. |
| [Voice synthesis](#音声合成) | None | Toggles whether balloon text is read aloud. |
| [Address bar](#アドレスバー) | Ctrl - Shift - U | Lets you enter a URL to download and install a file. |
| [Open file](#ファイルを開く) | Ctrl - O | Opens a file selected in a dialog, as if it had been dropped onto SSP. |
| [Select folder](#フォルダを選択する) | Ctrl - F | Opens a folder selected in a dialog, as if it had been dropped onto SSP. |
| Script log **【開発】** | Ctrl - L | Displays a history of executed scripts and errors. |
| Development palette **【開発】** | Ctrl - Shift - D | Opens a palette containing development settings for each ghost. |
| [Release ghost cache](#ゴーストキャッシュ開放) | None | Releases the ghost cache from memory. |
| [Organize / update FMO](#fmoの整理更新) | None | Organizes information used to communicate with other applications. |
| [Reload runtime information](#動作情報再読み込み) | None | Reloads ghost, balloon, and other files. |
| [Reload ghost](#ゴースト再読み込み) | None | Reloads the running ghost. |
| Force exit restricted mode **【開発】** | None | Forces restricted mode to end. |
| [Keep temporarily launched ghost](#一時起動ゴーストを保持) | Ctrl - K | Changes a temporarily launched ghost to the normal running state. |
| [Reset shell position](#シェル位置初期化) | Ctrl - Shift - F12 | Returns the ghost to its position at first launch. |
| [Reset balloon position](#バルーン位置初期化) | Ctrl - Shift - F10 | Returns the balloon to its default position. |
| [Hide balloons](#バルーンを消す) | Ctrl - Shift - Del | Closes open balloons. |

!!! tip "ヒント"

    The <strong>【開発】</strong> items (Script log, Development palette, and Force exit restricted mode) are not described in detail on this page.<br>
    For information about the menu and its features when developer features are enabled, see [Developer help](../dev/index.md).

## Item names and availability

### Item names changed by ghosts

Item names in the Utilities menu may vary depending on the ghost (their positions do not change).<br>
A ghost can use SHIORI resources to change item names (such as `calendarbutton.caption`; the name of the entire menu is `utilityrootbutton.caption`) or make items unavailable.

If you find this confusing, turn on “Do not use ghost-defined menus” in [Ghost (1)](../config/ghost.md) under Preferences. The menu will ignore the ghost’s settings and display the default item names and availability.

### When items are grayed out and unavailable

Depending on the ghost’s state, some items may be unavailable as described below. This is not a malfunction.

- **When opening the menu of a ghost launched temporarily via SSTP or similar means (the same applies while running SSP from a CD-ROM drive)**<br>
  “Calendar,” “SSP messenger,” and “NTP time sync” are unavailable, as is “Development palette” if developer features are enabled.<br>
  To switch the ghost to the normal running state, use “Keep temporarily launched ghost.”
- **While the ghost is minimized or unable to accept operations (restricted mode)**<br>
  In addition to the above, “Address bar,” “Check for SSP updates,” and “Reload ghost” are also unavailable.
- **Other cases**<br>
  “SSP messenger” is unavailable while “Use IP Messenger compatible mode” is off in [IM](../config/im.md) under Preferences.<br>
  “Keep temporarily launched ghost” is available only for temporarily launched ghosts.

## Explanation of each item

### Calendar

Launches the schedule management tool included with SSP.<br>
If the Calendar is already open, select this item again to close it (the item is checked while it is open).<br>
Keyboard shortcut: Ctrl - D<br>
⇒ For details, see the [Calendar](calendar/index.md) page.

### SSP messenger

Launches the messenger feature included with SSP.<br>
To use it, enable “Use IP Messenger compatibility mode” under [IM](../config/im.md) in Preferences (it is off by default).<br>
Keyboard shortcut: Ctrl - M<br>
⇒ For details, see the [SSP messenger](sspim/index.md) page.

### NTP time sync

Contacts an external server to check how far your computer's clock is off and corrects it if necessary.<br>
Recent operating systems generally synchronize the clock automatically. Use this feature if you need to synchronize it manually or are using an older OS.

When selected, the ghost starts saying that it is contacting the server. Once the result is available, the ghost reports how far the clock was off.<br>
If communication fails, the ghost tells you so.<br>
Whether the clock is actually changed depends on the ghost's response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires administrator privileges on the OS. If you do not have the necessary privileges, a confirmation dialog (UAC) may appear. “SSP Helper” shown in this dialog is a helper program included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can set the server to use under [Connection (1)](../config/conn1.md) in Preferences. You can also configure automatic clock synchronization at regular intervals in the same place. When performed automatically, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the permitted network connection times, a dialog may appear before execution asking whether to allow the connection.
- If the ghost is not accepting interruptions, selecting this item will only play a notification sound and will not perform the synchronization.
- This feature may be disabled or have no effect in some environments.

### Explorer

Launches the Explorer for managing ghosts, balloons, shells, headlines, plugins, and more.<br>
Keyboard shortcut: Ctrl - E<br>
⇒ For details, see the [Explorer](explorer/index.md) page.

### Picture viewer

Launches a viewer for displaying and performing simple edits on image files.<br>
⇒ For details, see the [Picture viewer](pictureviewer.md) page.

### Archive viewer

Launches a viewer for listing and extracting the contents of archive files and creating new archives.<br>
When selected, it opens without an archive loaded. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the [Archive viewer](archiveviewer.md) page.

### Backlog

Displays the Backlog (conversation history). You can review past conversations if you missed what was said.<br>
The item is named “Backlog/Conversation history” in the menu.<br>
Keyboard shortcut: Ctrl - B<br>
⇒ For details, see the [Backlog](backlog.md) page.

### Check for SSP updates

Immediately checks whether an SSP update is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed with the update.
- If you already have the latest version, or if the check fails, a dialog informs you of the result.

For more information about SSP updates, also see [Updating SSP](../howto/verup.md).

### Speech recognition

This is a command-based speech recognition feature that responds to predefined words. Select it to open the speech recognition palette. Select it again to close the palette.<br>
⇒ For details, see the [Speech recognition](speech-recognition.md) page.<br>
You can configure it under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Speaks the content displayed in the balloon using voice synthesis.<br>
Each time you select this item, it toggles on or off. The item is checked while it is on. Its on/off state is retained the next time SSP starts.<br>
⇒ For details, see the [Voice synthesis](speech-synthesis.md) page.<br>
You can configure the voice, speed, volume, and other options under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address input box, downloads the file at the entered URL, and attempts to install it.<br>
This works essentially the same way as installing by **dragging and dropping** a link from a browser.<br>
Use it when dragging and dropping a link does not work properly due to browser behavior or other reasons.<br>
Keyboard shortcut: Ctrl - Shift - U

### Open file

Opens a file selection dialog and attempts to open the selected file in SSP. You can select one file at a time.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if the file is a ghost installation file, installation will begin).<br>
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
Ghosts cleared from the cache will take a little longer to start next time, as they will no longer benefit from the cache.

!!! tip "ヒント"

    When multiple ghosts are running and some are switched or closed, the ghost cache keeps their information in memory for a certain period to save time when restarting them.<br>
    You can configure it under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up and update FMO

Cleans up and updates SSP's information used to interact with other applications. Invalid information is removed, and the information is updated to reflect the current running state.<br>
You generally do not need to use this when running SSP on its own.<br>
When using SSP alongside other applications that communicate via SSTP, this may resolve problems such as SSTP messages not being received correctly.

### Reload runtime information

Reloads files for ghosts, shells, balloons, headlines, plugins, Calendar skins, and Schedule sensors. The shell reloaded is the one belonging to the ghost whose menu is open. It also rebuilds the menus for all running ghosts.<br>
Use this to reflect changes when you have directly moved or deleted files while SSP is running.<br>
This serves the same purpose as using File→Reload for every category in [Explorer](explorer/index.md).

### Reload ghost

Reloads the running ghost. This is the same as selecting the currently running ghost again from the Change ghost menu.<br>
Use this to apply changes when you have directly edited a ghost's files, for example.

### Keep temporarily started ghost

Fully loads a ghost that was started temporarily by an SSTP request or similar instruction, keeping it running.<br>
The ghost enters the same state as when started normally, begins its startup talk, and makes all menu functions available.<br>
This option can only be selected for a temporarily started ghost.<br>
Shortcut key: Ctrl - K

### Reset shell position

Returns the ghost whose menu is open to its initial startup position. This applies to all characters in the ghost, including the main and secondary characters.<br>
This may bring the ghost back if it has moved off-screen.<br>
If windows such as the developer palette are open, they are also reopened at their initial positions.<br>
Shortcut key: Ctrl - Shift - F12

If the ghost responds to the SHIORI event `OnResetWindowPos`, that response is executed. For ghosts that do not respond, SSP restores the position using its default behavior.

### Reset balloon position

Resets the balloon positions for the ghost whose menu is open. Balloons that have been moved by dragging return to their default positions relative to each character.<br>
This may bring balloons back if they have moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons for all characters in the ghost whose menu is open.<br>
You can also do this using the [shortcut key](shortcut.md) “Ctrl-Shift-Del”.<br>
However, balloons may not close while the ghost is talking, displaying choices, or waiting for input.

## Features not in the Utilities menu

The following features do not have entries in the Utilities menu.

- **Window mode**<br>
  Switch modes using the three “Window mode” options under “Options” in the right-click menu. ⇒ [Window mode](windowmode.md)
- **Shortcut keys**<br>
  Shortcut keys are assigned to Utilities menu items as well as operations not found in the menu. ⇒ [Shortcut key list](shortcut.md)
- **Startup options**<br>
  Add these to ssp.exe to change how it starts. ⇒ [Startup option list](option.md)
- **MCP server support and other features**<br>
  These include integration with AI (LLMs) and experimental features. ⇒ [Features not in the menu](other.md)
