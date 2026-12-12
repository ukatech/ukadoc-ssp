# Features menu

The submenu opened from "Features" in the right-click menu is called the Features menu.<br>
It brings together tools included with SSP, such as Calendar, SSP messenger, and Explorer, as well as options for checking for SSP updates, opening files and folders, reloading ghosts, and bringing ghosts back onto the screen.

The Features menu is only available in the [right-click menu](../howto/rclick.md) on the sakura side (main character). It does not appear in the menu on the unyuu side (subcharacter).<br>
Even if the shell is off-screen, you can open the same menu by **right-clicking** the ghost's icon in the system tray.

## List of items

Items are listed in menu order. Shortcut keys work without opening the Features menu (see the full [shortcut list](shortcut.md)).<br>
Items marked <strong>【開発】</strong> are shown only when "Enable developer features" is enabled under "[General](../config/ippan.md)" in Preferences.

| Item | Shortcut key | Description |
|---|---|---|
| [Calendar](#カレンダー) | Ctrl - D | Opens or closes the schedule management tool. |
| [SSP messenger](#sspメッセンジャ) | Ctrl - M | Opens the messenger. |
| [NTP time sync](#時刻合わせ) | None | Synchronizes the computer's clock with an external server. |
| [Explorer](#エクスプローラ) | Ctrl - E | Manages ghosts, balloons, shells, and more. |
| [Picture viewer](#画像ビューワ) | None | Displays images and allows basic editing. |
| [Archive viewer](#アーカイブビューワ) | None | Lists and extracts the contents of archive files and creates new archives. |
| [Backlog / conversation history](#バックログ) | Ctrl - B | Lets you review past conversations. |
| [Check for SSP updates](#本体更新をチェック) | None | Immediately checks whether an SSP update is available. |
| [Speech recognition](#音声認識) | None | Opens or closes the palette for voice control. |
| [Voice synthesis](#音声合成) | None | Toggles whether text in balloons is read aloud. |
| [Address bar](#アドレスバー) | Ctrl - Shift - U | Downloads and installs a file from a URL. |
| [Open file](#ファイルを開く) | Ctrl - O | Opens a file selected in a dialog as if it had been dropped onto the ghost. |
| [Select folder](#フォルダを選択する) | Ctrl - F | Opens a folder selected in a dialog as if it had been dropped onto the ghost. |
| Script log **【開発】** | Ctrl - L | Displays a history of executed scripts and errors. |
| Development palette **【開発】** | Ctrl - Shift - D | Opens a palette of development settings for each ghost. |
| [Release ghost cache](#ゴーストキャッシュ開放) | None | Releases the ghost cache held in memory. |
| [Organize / update FMO](#fmoの整理更新) | None | Organizes information used to interact with other applications. |
| [Reload runtime information](#動作情報再読み込み) | None | Reloads files for ghosts, balloons, and more. |
| [Reload ghost](#ゴースト再読み込み) | None | Reloads the running ghost. |
| Force exit restricted mode **【開発】** | None | Forcibly exits restricted mode. |
| [Keep temporarily launched ghost](#一時起動ゴーストを保持) | Ctrl - K | Changes a temporarily launched ghost to a normally running ghost. |
| [Reset shell position](#シェル位置初期化) | Ctrl - Shift - F12 | Returns the ghost to its position at first launch. |
| [Reset balloon position](#バルーン位置初期化) | Ctrl - Shift - F10 | Returns the balloon to its default position. |
| [Hide balloon](#バルーンを消す) | Ctrl - Shift - Del | Closes the open balloon. |

!!! tip "ヒント"

    The <strong>【開発】</strong> items (Script log, Development palette, and Force exit restricted mode) are not covered in detail on this page.<br>
    For information about the menu and its features when developer features are enabled, see the [developer help](../dev/index.md) page.

## Item names and availability

### Item names changed by ghosts

The names of Features menu items may vary depending on the ghost (their positions remain the same).<br>
A ghost can use SHIORI resources to change item names (such as `calendarbutton.caption`; the name of the entire menu is `utilityrootbutton.caption`) or make items unavailable.

If you find this confusing, enable "Do not use ghost-defined menus" under "[Ghost (1)](../config/ghost.md)" in Preferences. This ignores the ghost's settings and displays the menu with its default item names and availability.

### When items are grayed out and unavailable

Depending on the ghost's state, some items may be unavailable as described below. This is not a malfunction.

- **When you open the menu of a ghost temporarily launched via SSTP or a similar method (the same applies while SSP is running from a CD-ROM drive)**<br>
  "Calendar", "SSP messenger", and "NTP time sync" are unavailable, as is "Development palette" if developer features are enabled.<br>
  To change the ghost to a normally running state, use "Keep temporarily launched ghost".
- **While the ghost is minimized or unable to accept input (restricted mode)**<br>
  In addition to the above, "Address bar", "Check for SSP updates", and "Reload ghost" are also unavailable.
- **Other cases**<br>
  "SSP messenger" is unavailable while "Use IP Messenger compatibility mode" is disabled under "[IM](../config/im.md)" in Preferences.<br>
  "Keep temporarily launched ghost" is available only for temporarily launched ghosts.

## Feature descriptions

### Calendar

Launches the schedule management tool included with SSP.<br>
If the Calendar is already open, selecting this again closes it (the item is checked while it is open).<br>
Shortcut key: Ctrl - D<br>
⇒ For details, see the [Calendar](calendar/index.md) page.

### SSP messenger

Launches the messenger feature included with SSP.<br>
To use it, turn on “Use IP Messenger compatible mode” under [IM](../config/im.md) in Preferences (it is off by default).<br>
Shortcut key: Ctrl - M<br>
⇒ For details, see the [SSP messenger](sspim/index.md) page.

### NTP time sync

Contacts an external server to check whether your computer's clock is inaccurate, and corrects it if necessary.<br>
Recent operating systems appear to synchronize the clock automatically. Use this feature if you need to synchronize it manually or are using an older OS.

When you select it, the ghost will say that it is contacting the server, then report how far off the clock was once the result is available.<br>
If the connection fails, the ghost will tell you.<br>
Whether the clock is actually changed depends on the ghost's response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires administrator privileges on the OS. If you do not have them, a confirmation dialog (UAC) may appear. “SSP Helper” in this dialog is a helper program included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can configure the server to use under [Connection (1)](../config/conn1.md) in Preferences. You can also set the clock to synchronize automatically at regular intervals there. When synchronization is automatic, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the allowed network connection time, a dialog may ask you to confirm the connection before proceeding.
- If the ghost is not accepting interruptions, selecting this will only play a notification sound; the synchronization will not run.
- This feature may be unavailable or have no effect in some environments.

### Explorer

Launches Explorer, which manages ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut key: Ctrl - E<br>
⇒ For details, see the [Explorer](explorer/index.md) page.

### Picture viewer

Launches a viewer for displaying and making simple edits to image files.<br>
⇒ For details, see the [Picture viewer](pictureviewer.md) page.

### Archive viewer

Launches a viewer for listing and extracting the contents of archive files and creating new archives.<br>
It opens without an archive loaded. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the [Archive viewer](archiveviewer.md) page.

### Backlog

Displays the Backlog (speech history). You can check past conversations if you missed something the ghost said.<br>
The menu item is named “Backlog/Speech history”.<br>
Shortcut key: Ctrl - B<br>
⇒ For details, see the [Backlog](backlog.md) page.

### Check for SSP updates

Immediately checks whether an update for SSP is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed with the update.
- If SSP is already up to date or the check fails, a dialog will let you know.

See also [Updating SSP](../howto/verup.md) for more information about SSP updates.

### Speech recognition

This is a command-based speech recognition feature that responds to predefined words. Selecting it opens the Speech recognition palette. Select it again to close the palette.<br>
⇒ For details, see the [Speech recognition](speech-recognition.md) page.<br>
You can configure it under [Speech recognition/Synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Speaks the text displayed in the balloon using Voice synthesis.<br>
Each time you select it, it toggles on or off, and the item is checked while it is on. The on/off state is retained the next time SSP starts.<br>
⇒ For details, see the [Voice synthesis](speech-synthesis.md) page.<br>
You can configure the voice, speed, volume, and other settings under [Speech recognition/Synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address input box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as installing by **dragging and dropping** a link from a browser.<br>
Use this when drag-and-drop from a link does not work properly, for example because of browser behavior.<br>
Shortcut key: Ctrl - Shift - U

### Open file

Opens a file selection dialog, and SSP attempts to open the selected file. You can select one file at a time.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation begins).<br>
Use this when drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut key: Ctrl - O

### Select folder

Opens a folder selection dialog, and SSP attempts to open the selected folder. You can select one folder at a time.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this when drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut key: Ctrl - F

### Release ghost cache

Releases the ghost cache from memory. This also clears up memory used by SSP.<br>
The cache is managed automatically, so you normally do not need to use this.<br>
Use this if memory usage becomes excessive after switching between many ghosts over a long period.<br>
Ghosts released from the cache will no longer benefit from it the next time they start, so they will take a little longer to start.

!!! tip "ヒント"

    When multiple ghosts are running and you switch or close only some of them, the ghost cache saves their information in memory for a set time to make them faster to restart.<br>
    You can configure this under "[Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御)" in Preferences.

### Clean up / update FMO

Cleans up and updates SSP information used to communicate with other applications. Invalid information is removed, and the remaining information is brought up to date with what is currently running.<br>
You generally do not need to use this when running SSP on its own.<br>
When using SSP alongside other applications that use SSTP communication, this may resolve problems such as SSTP messages not being delivered correctly.

### Reload runtime information

Reloads the files for ghosts, shells, balloons, headlines, plugins, calendar skins, and Schedule sensors. The shell reloaded belongs to the ghost whose menu is open. It also rebuilds the menus for all running ghosts.<br>
Use this to reflect changes made by directly moving or deleting files while SSP is running.<br>
This serves the same purpose as using File→Reload for every type in [Explorer](explorer/index.md).

### Reload ghost

Reloads the running ghost. This is the same as selecting the currently running ghost again from the Change ghost menu.<br>
Use this to apply changes after directly editing the ghost's files, for example.

### Keep temporarily started ghost

Fully loads a ghost that was started temporarily by an SSTP request or similar instruction, keeping it running.<br>
The ghost then enters the same state as a normally started ghost, begins its startup talk, and makes the menu's features available.<br>
This option can only be selected for a temporarily started ghost.<br>
Shortcut key: Ctrl - K

### Reset shell position

Returns the display position of the ghost whose menu is open to its position when first started. This applies to all characters in the ghost, including the main and sub-characters.<br>
This may bring a ghost back if it has moved off-screen.<br>
If windows such as the development palette are open, they are also reopened at their initial positions.<br>
Shortcut key: Ctrl - Shift - F12

If the ghost responds to the SHIORI event `OnResetWindowPos`, that response is executed. For ghosts that do not respond, SSP resets the position using its default behavior.

### Reset balloon position

Resets the balloon positions for the ghost whose menu is open. Balloons moved by dragging return to their default positions relative to each character.<br>
This may bring a balloon back if it has moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons for all characters in the ghost whose menu is open.<br>
You can also do this using the [shortcut key](shortcut.md) "Ctrl-Shift-Del".<br>
However, balloons may not close while the ghost is talking, displaying choices, or waiting for input.

## Features not in the Features menu

The following features have no entries in the Features menu.

- **Window mode**<br>
  Switch modes using the 3 Window mode options under "Settings" in the right-click menu. ⇒ "[Window mode](windowmode.md)"
- **Shortcut keys**<br>
  Shortcut keys are assigned to Features menu items as well as actions not found in the menu. ⇒ "[Shortcut list](shortcut.md)"
- **Startup options**<br>
  Add these to ssp.exe to change how it starts. ⇒ "[Startup options list](option.md)"
- **MCP server support and other features**<br>
  These include integration with AI (LLMs) and experimental features. ⇒ "[Features not in the menu](other.md)"
