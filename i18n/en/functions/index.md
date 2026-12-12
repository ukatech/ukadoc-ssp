# Functions

This page explains the various SSP features available from the Functions submenu of the [right-click menu](../howto/rclick.md).

Item names may differ depending on the ghost, but their positions remain the same.<br>
If you find this confusing, you can turn off ghost-defined menu displays under [Ghost (1)](../config/ghost.md) in Preferences.

!!! tip "ヒント"

    Some items in this submenu appear only when [development mode is on](../config/ippan.md), such as Force exit restricted mode, Script log, and the development palette. These are omitted from this page.<br>
    For information about the menus and features available in development mode, see the [Developer help](../dev/index.md) page.

## When items are grayed out

Depending on the ghost's state, some items may be unavailable, as described below. This is not a malfunction.

- **When you open the menu of a ghost started temporarily via SSTP or a similar method**<br>
  Calendar, SSP messenger, and NTP time sync are unavailable.<br>
  To keep the ghost running normally, use Keep temporarily started ghost.
- **While the ghost is minimized or not accepting input (restricted mode)**<br>
  In addition to the above, Address bar, Check for SSP updates, and Reload ghost are unavailable.
- **Other cases**<br>
  SSP messenger is unavailable while Use IP Messenger compatibility mode is off under [IM](../config/im.md) in Preferences.<br>
  Keep temporarily started ghost is available only for temporarily started ghosts.

## Item descriptions

### Calendar

Starts the schedule management tool included with SSP.<br>
If the calendar is already open, selecting this again closes it. The item is checked while the calendar is open.<br>
Shortcut key: Ctrl - D<br>
⇒ For details, see the [Calendar](calendar/index.md) page.

### SSP messenger

Starts the messenger feature included with SSP.<br>
To use it, turn on Use IP Messenger compatibility mode under [IM](../config/im.md) in Preferences. It is off by default.<br>
Shortcut key: Ctrl - M<br>
⇒ For details, see the [SSP messenger](sspim/index.md) page.

### NTP time sync

Contacts an external server to check your computer's clock and corrects it if necessary.<br>
Recent operating systems generally synchronize the clock automatically. Use this feature if you need to synchronize it manually or are using an older OS.

When selected, the ghost will say that it is contacting the server, then report how far off the clock was when the result is available.<br>
If the connection fails, the ghost will tell you.<br>
Whether the clock is actually changed depends on the ghost's response. Some ghosts ask for confirmation, while others only report the result.

- Changing the clock requires OS administrator privileges. If you do not have them, a confirmation dialog (UAC) may appear. "SSP Helper" in this dialog is a helper program included with SSP. For details, see [About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき).
- You can configure the server to use under [Connection (1)](../config/conn1.md) in Preferences. You can also configure automatic clock synchronization at regular intervals there. When performed automatically, the clock is corrected without interaction with the ghost.
- Depending on settings such as the permitted network connection time, a dialog may appear before execution asking whether to allow the connection.
- This feature may be unavailable or have no effect in some environments.

### Explorer

Starts the Explorer for managing ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut key: Ctrl - E<br>
⇒ For details, see the [Explorer](explorer/index.md) page.

### Picture viewer

Starts the viewer for displaying and performing basic editing of image files.<br>
⇒ For details, see the [Picture viewer](pictureviewer.md) page.

### Archive viewer

Starts the viewer for browsing and extracting the contents of archive files or creating new archives.<br>
When launched, no archive is open initially. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the [Archive viewer](archiveviewer.md) page.

### Backlog

Displays the backlog (speech history), so you can review past conversations if you missed something.<br>
Shortcut key: Ctrl - B

- Each ghost has a separate history. Speech is ordered from oldest at the top to newest at the bottom. When opened, the view is positioned at the latest speech.
- Each utterance appears in a speech bubble with an image of the character's face to show who spoke. You can scroll back through a long history using the mouse wheel or scrollbar.
- Normally, the backlog appears in a separate window. When reopened, it uses the same position and size as before. The date and time of the latest utterance (Update : year-month-day hour:minute:second) appear at the bottom of this window.
- In [Window mode](windowmode.md), if Integrate backlog/speech history is on, the backlog appears within the same window as the ghost. For details, see [Backlog integration](windowmode.md#バックログの統合).

### Check for SSP updates

Immediately checks whether an update is available for SSP.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed with the update.
- If SSP is already up to date or the check fails, a dialog notifies you.

For more information about updating SSP, see [Updating SSP](../howto/verup.md).

### Speech recognition

This is a command-based speech recognition feature that responds to predefined phrases. Select it to open the speech recognition palette.<br>
⇒ For details, see [Speech recognition](speech-recognition.md).<br>
You can configure it under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Uses voice synthesis to speak the text displayed in the balloon.<br>
Select this option to toggle it on or off. A check mark appears next to it while it is on. The setting is retained the next time SSP starts.<br>
⇒ For details, see [Voice synthesis](speech-synthesis.md).<br>
You can choose the voice and adjust its speed, volume, and other settings under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address entry box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as installing by **dragging and dropping** a link from your browser.<br>
Use this if dragging and dropping a link does not work properly due to browser behavior or other reasons.<br>
Shortcut: Ctrl - Shift - U

### Open file

Opens a file selection dialog and has SSP attempt to open the selected file.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation begins).<br>
Use this if drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut: Ctrl - O

### Select folder

Opens a folder selection dialog and has SSP attempt to open the selected folder.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this if drag and drop does not work properly, such as in a Wine environment.<br>
Shortcut: Ctrl - F

### Release ghost cache

Releases the ghost cache from memory. This also cleans up the memory used by SSP.<br>
The cache is managed automatically, so you do not normally need to use this.<br>
Use it when memory usage has become high after switching between many ghosts over a long period, for example.<br>
Released ghosts will not benefit from the cache the next time they start, so they will take a little longer to load.

!!! tip "ヒント"

    When multiple ghosts are running and you switch or close only some of them, the ghost cache keeps their information in memory for a set period to save time if they are started again.<br>
    You can configure it under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up/update FMO

Cleans up and updates the SSP information used to communicate with other applications. Invalid information is removed, and the remaining information is updated to reflect what is currently running.<br>
You generally do not need to use this when running SSP on its own.<br>
When using SSP alongside other applications that communicate via SSTP, this may resolve problems such as SSTP messages not being delivered correctly.

### Reload runtime information

Reloads all files for loaded ghosts, balloons, headlines, plugins, and other components.<br>
Use this to apply changes after directly moving or deleting files while SSP is running.<br>
This is equivalent to selecting File→Reload for every type in [Explorer](explorer/index.md).

### Reload ghost

Reloads the currently running ghost. This is the same as selecting the current ghost again from the Change ghost menu.<br>
Use this to apply changes after directly editing a ghost's files, for example.

### Keep temporarily started ghost running

Fully loads a ghost that was temporarily started by an SSTP request or similar instruction, keeping it running.<br>
The ghost enters the same state as when started normally, begins its startup talk, and makes the usual menu functions available.<br>
This option can only be selected for a temporarily started ghost.<br>
Shortcut: Ctrl - K

### Reset shell position

Returns the display position of the ghost whose menu is open to its position on first startup. This applies to all characters in the ghost, including the main and sub characters.<br>
This may help bring a ghost back if it has moved off-screen.<br>
Shortcut: Ctrl - Shift - F12

### Reset balloon position

Resets the balloon position for the ghost whose menu is open. Balloons moved by dragging return to their default positions relative to each character.<br>
This may help recover a balloon that has moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons for all characters of the ghost whose menu is open.<br>
You can also use the [shortcut key](shortcut.md) "Ctrl-Shift-Del".<br>
However, balloons may not close while the ghost is talking, displaying choices, or waiting for input.
