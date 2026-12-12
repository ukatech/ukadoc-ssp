# Features

This page explains the SSP features available from the Features submenu of the [right-click menu](../howto/rclick.md).

Item names may vary depending on the ghost (their positions stay the same).<br>
If you find this confusing, you can turn off ghost-defined menu labels under [Ghost (1)](../config/ghost.md) in Preferences.

!!! tip "ヒント"

    This submenu includes items that are shown only when [development mode is on](../config/ippan.md), such as Force exit restricted mode, Script log, and the development palette. They are omitted from this page.<br>
    For the menu and its features in development mode, see the [Developer help](../dev/index.md) page.

## When items are grayed out

Depending on the ghost's state, some items may be unavailable, as described below. This is not a malfunction.

- **When you open the menu of a ghost temporarily launched via SSTP or a similar method**<br>
  Calendar, SSP messenger, and NTP time sync are unavailable.<br>
  To make it a normally launched ghost, use Keep temporarily launched ghost.
- **While the ghost is minimized or cannot accept input (restricted mode)**<br>
  In addition to the above, Address bar, Check for SSP updates, and Reload ghost are unavailable.
- **Other cases**<br>
  SSP messenger is unavailable while Use IP Messenger compatibility mode is off under [IM](../config/im.md) in Preferences.<br>
  Keep temporarily launched ghost is available only for temporarily launched ghosts.

## Item descriptions

### Calendar

Launches the schedule management tool included with SSP.<br>
Selecting it again while it is open closes the Calendar (the item is checked while it is open).<br>
Shortcut: Ctrl - D<br>
⇒ For details, see the [Calendar](calendar/index.md) page.

### SSP messenger

Launches the messenger feature included with SSP.<br>
To use it, turn on Use IP Messenger compatibility mode under [IM](../config/im.md) in Preferences (it is off by default).<br>
Shortcut: Ctrl - M<br>
⇒ For details, see the [SSP messenger](sspim/index.md) page.

### NTP time sync

Contacts an external server to check whether your computer's clock is out of sync and corrects it if necessary.<br>
Modern operating systems generally synchronize the clock automatically. Use this feature if you need to synchronize it manually or are using an older operating system.

When you select it, the ghost says that it is contacting the server, then reports how far off the clock was when the result arrives.<br>
If the connection fails, the ghost reports the failure.<br>
Whether the clock is actually changed depends on the ghost's response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires OS administrator privileges. If you do not have the required privileges, a confirmation dialog (UAC) may appear. The "SSP Helper" shown in this dialog is a utility included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can configure the server under [Connection (1)](../config/conn1.md) in Preferences. You can also set the clock to synchronize automatically at regular intervals there. When synchronization is automatic, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the permitted network connection times, a dialog may ask you to confirm the connection before proceeding.
- This feature may be unavailable or have no effect in some environments.

### Explorer

Launches Explorer, which manages ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut: Ctrl - E<br>
⇒ For details, see the [Explorer](explorer/index.md) page.

### Picture viewer

Launches a viewer for displaying and making simple edits to image files.<br>
⇒ For details, see the [Picture viewer](pictureviewer.md) page.

### Archive viewer

Launches a viewer for displaying and making simple edits to archive files.<br>
When launched, it does not have an archive open yet. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the [Archive viewer](archiveviewer.md) page.

### Backlog

Displays the backlog (speech history). You can check past conversations if you missed something.<br>
Shortcut: Ctrl - B

- Each ghost has its own history. Entries are arranged from oldest at the top to newest at the bottom. When you open it, the latest entry is visible.
- Each entry is displayed as a speech bubble with an image of the character's face so you can tell who spoke. You can scroll back through a long history using the mouse wheel or scrollbar.
- Normally, the backlog appears in a separate window. When reopened after being closed, it appears at its previous position and size. The date and time of the latest entry are shown at the bottom of the window (Update : year-month-day hour:minute:second).
- If Integrate backlog/speech history is on in [Window mode](windowmode.md), the backlog appears within the same window as the ghost. For details, see [Integrating the backlog](windowmode.md#バックログの統合).

### Check for SSP updates

Checks immediately whether an SSP update is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed.
- If SSP is already up to date or the check fails, a dialog notifies you.

For more information about SSP updates, see [Updating SSP](../howto/verup.md).

### Speech recognition

This is a command-based speech recognition feature that responds to predefined phrases. Select it to open the speech recognition palette.<br>
⇒ For details, see [Speech recognition](speech-recognition.md).<br>
You can configure it under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Reads aloud exactly what is said in the balloon using voice synthesis.<br>
Select this item to toggle it on or off. A check mark appears next to it while it is on. The setting is retained the next time SSP starts.<br>
⇒ For details, see [Voice synthesis](speech-synthesis.md).<br>
You can select a voice and adjust the speed, volume, and other options under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address input box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as installing a file by **dragging and dropping** a link from a browser.<br>
Use this if dragging and dropping a link does not work properly, for example because of the browser's behavior.<br>
Shortcut: Ctrl - Shift - U

### Open file

Opens a file selection dialog and attempts to open the selected file in SSP.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation begins).<br>
Use this if dragging and dropping does not work properly, for example in a Wine environment.<br>
Shortcut: Ctrl - O

### Select folder

Opens a folder selection dialog and attempts to open the selected folder in SSP.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this if dragging and dropping does not work properly, for example in a Wine environment.<br>
Shortcut: Ctrl - F

### Clear ghost cache

Clears the ghost cache from memory. This also cleans up the memory used by SSP.<br>
The cache is managed automatically, so you normally do not need to use this.<br>
Use it, for example, if memory consumption becomes high after switching between many ghosts over a long period.<br>
Ghosts cleared from the cache will no longer benefit from it the next time they start, so they will take a little longer to start.

!!! tip "ヒント"

    When multiple ghosts are running and you switch or close only some of them, the ghost cache keeps information about those ghosts in memory for a certain period to save time when they are started again.<br>
    You can configure it under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up/update FMO

Cleans up and updates the SSP information used to interact with other applications. Invalid information is removed, and the remaining information reflects the current running state.<br>
You generally do not need to use this when running SSP on its own.<br>
When using SSP alongside other applications that communicate via SSTP, this may resolve issues such as SSTP messages not being delivered properly.

### Reload runtime information

Reloads all files for loaded ghosts, balloons, headlines, plugins, and so on.<br>
Use this to reflect changes when you have directly moved or deleted files while SSP is running.<br>
This is equivalent to using File→Reload for every category in [Explorer](explorer/index.md).

### Reload ghost

Reloads the currently running ghost. This is the same as selecting the current ghost again in the Change ghost menu.<br>
Use this to apply changes after directly editing a ghost's files.

### Keep temporarily started ghost

Fully loads a ghost that was temporarily started by an SSTP request or similar instruction, and keeps it running.<br>
The ghost then behaves as if it had been started normally: its startup talk begins, and the menu features become available.<br>
This item can only be selected for a temporarily started ghost.<br>
Shortcut: Ctrl - K

### Reset shell position

Returns the position of the ghost whose menu is open to its initial position. This applies to all characters in that ghost, including the main and sub-characters.<br>
This may help bring a ghost back if it has moved off-screen.<br>
Shortcut: Ctrl - Shift - F12

### Reset balloon position

Resets the display position of the balloons for the ghost whose menu is open. Balloons moved by dragging return to their default positions relative to each character.<br>
This may help restore a balloon that has moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons of all characters in the ghost whose menu is open.<br>
You can also use the [shortcut key](shortcut.md) “Ctrl-Shift-Del”.<br>
However, balloons may not close while the ghost is speaking, displaying choices, or waiting for input.
