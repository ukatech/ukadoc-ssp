# Functions

This page explains the various SSP functions available from the Functions submenu of the [right-click menu](../howto/rclick.md).

Item names may vary depending on the ghost (their positions stay the same).<br>
If you find them confusing, you can turn off ghost-defined menu labels under [Ghost (1)](../config/ghost.md) in Preferences.

!!! tip "ヒント"

    This submenu contains items that are only shown when [development mode is on](../config/ippan.md), such as forcefully disabling restricted mode, Script log, and the development palette. These are omitted from this page.<br>
    For information about the menu and its functions in development mode, see the [developer help](../dev/index.md).

## When items are grayed out and cannot be selected

Some items cannot be selected depending on the ghost's state, as described below. This is not a malfunction.

- **When you open the menu of a ghost started temporarily via SSTP or a similar method**<br>
  Calendar, SSP messenger, and NTP time sync cannot be selected.<br>
  To keep the ghost running normally, use “Keep temporarily started ghost.”
- **While the ghost is minimized or not accepting input (restricted mode)**<br>
  In addition to the above, Address bar, Check for SSP updates, and Reload ghost cannot be selected.
- **Other cases**<br>
  SSP messenger cannot be selected while “Use IP Messenger compatibility mode” is off under [IM](../config/im.md) in Preferences.<br>
  “Keep temporarily started ghost” can only be selected for a temporarily started ghost.

## Item descriptions

### Calendar

Starts the schedule management tool included with SSP.<br>
If it is already open, selecting this item again closes it (the item is checked while it is open).<br>
Shortcut: Ctrl - D<br>
⇒ For details, see [Calendar](calendar/index.md).

### SSP messenger

Starts the messenger function included with SSP.<br>
To use it, turn on “Use IP Messenger compatibility mode” under [IM](../config/im.md) in Preferences (it is off by default).<br>
Shortcut: Ctrl - M<br>
⇒ For details, see [SSP messenger](sspim/index.md).

### NTP time sync

Contacts an external server to check whether your computer's clock is off and corrects it if necessary.<br>
Recent operating systems appear to synchronize the clock automatically. Use this if you need to set it manually or are using an older OS.

When selected, the ghost says it is contacting the server and reports how far off the clock was once the result is available.<br>
If the connection fails, the ghost reports the failure.<br>
Whether the clock is actually changed depends on the ghost's response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires OS administrator privileges. If you do not have the required privileges, a confirmation dialog (UAC) may appear. “SSP Helper” in this dialog is a utility included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can configure the server under [Connection (1)](../config/conn1.md) in Preferences. You can also set the clock to synchronize automatically at regular intervals in the same place. When synchronization is automatic, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the permitted network connection time, a dialog may ask you to confirm the connection before proceeding.
- This may be disabled or have no effect in some environments.

### Explorer

Opens Explorer, where you can manage ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut: Ctrl - E<br>
⇒ For details, see [Explorer](explorer/index.md).

### Picture viewer

Opens a viewer for displaying and making simple edits to image files.<br>
⇒ For details, see [Picture viewer](pictureviewer.md).

### Archive viewer

Opens a viewer for listing and extracting the contents of archive files and creating new archives.<br>
When launched, no archive is open yet. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see [Archive viewer](archiveviewer.md).

### Backlog

Displays the Backlog (speech history). You can review past conversations if you missed something that was said.<br>
Shortcut: Ctrl - B<br>
⇒ For details, see [Backlog](backlog.md).

### Check for SSP updates

Immediately checks whether an update to SSP is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed with the update.
- If SSP is already up to date or the check fails, a dialog informs you of the result.

For more information about SSP updates, see [Updating SSP](../howto/verup.md).

### Speech recognition

This is a command-based Speech recognition feature that responds to predefined phrases. Select it to open the Speech recognition palette. Select it again to close the palette.<br>
⇒ For details, see the [Speech recognition](speech-recognition.md) page.<br>
You can configure it under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Speaks the text displayed in the balloon using Voice synthesis.<br>
Select this option to toggle it on or off. A check mark appears next to the option while it is on. The on/off state is retained the next time SSP starts.<br>
⇒ For details, see the [Voice synthesis](speech-synthesis.md) page.<br>
You can configure the voice, speed, volume, and other settings under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address input box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as installing by **dragging and dropping** a link from your browser.<br>
Use this when dragging and dropping a link does not work properly, for example due to browser behavior.<br>
Shortcut key: Ctrl - Shift - U

### Open file

Opens a file selection dialog and attempts to open the selected file in SSP.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation begins).<br>
Use this when drag and drop does not work properly, for example in a Wine environment.<br>
Shortcut key: Ctrl - O

### Select folder

Opens a folder selection dialog and attempts to open the selected folder in SSP.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this when drag and drop does not work properly, for example in a Wine environment.<br>
Shortcut key: Ctrl - F

### Release ghost cache

Releases the ghost cache from memory. This also cleans up the memory used by SSP.<br>
The cache is managed automatically, so you normally do not need to use this.<br>
Use it if memory usage becomes high after switching between many ghosts over a long period.<br>
The next time you start a ghost whose cache was released, it will take a little longer to start because it can no longer benefit from the cache.

!!! tip "ヒント"

    When multiple ghosts are running and you switch or close only some of them, the ghost cache keeps their information in memory for a certain period to save time when restarting them.<br>
    You can configure this under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up/update FMO

Cleans up and updates SSP's information used to communicate with other applications. Invalid information is removed, and the data is brought into line with the current running state.<br>
You normally do not need to use this when running SSP on its own.<br>
When using SSP alongside other applications that use SSTP communication, this may resolve problems such as SSTP messages not being delivered correctly.

### Reload runtime information

Reloads all files for loaded ghosts, balloons, headlines, plugins, and so on.<br>
Use this to reflect changes made by directly moving or deleting files while SSP is running.<br>
This is equivalent to using File→Reload for every category in [Explorer](explorer/index.md).

### Reload ghost

Reloads the running ghost. This is the same as selecting the currently running ghost again from the Change ghost menu.<br>
Use this to reflect changes made directly to the ghost's files.

### Keep temporarily started ghost

Fully loads a ghost that was started temporarily by an SSTP request or similar means and keeps it running.<br>
The ghost enters the same state as when started normally, begins its startup talk, and makes its menu functions available.<br>
This option is available only for temporarily started ghosts.<br>
Shortcut key: Ctrl - K

### Reset shell position

Returns the display position of the ghost whose menu is open to its position at first startup. This applies to all characters in the ghost, including the main and sub characters.<br>
Use this to bring a ghost back if it has moved off-screen.<br>
Shortcut key: Ctrl - Shift - F12

### Reset balloon position

Resets the balloon positions for the ghost whose menu is open. Balloons that have been moved by dragging return to their default positions relative to each character.<br>
Use this to bring balloons back if they have moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons for all characters in the ghost whose menu is open.<br>
You can also do this with the [shortcut key](shortcut.md) "Ctrl-Shift-Del".<br>
However, balloons may not close while the ghost is talking, displaying choices, or waiting for input.
