# Functions

This page explains the SSP functions available from the “Functions” submenu of the [right-click menu](../howto/rclick.md).

The item names may vary depending on the ghost (their positions stay the same).<br>
If you find them confusing, you can turn off ghost-defined menu labels in “[Ghost (1)](../config/ghost.md)” in Preferences.

!!! tip "ヒント"

    Some items in this submenu are only visible when [development mode is on](../config/ippan.md), such as Force exit restriction mode, Script log, and Development palette. These are omitted from this page.<br>
    For information about the menu and its functions in development mode, see the “[Developer help](../dev/index.md)” page.

## When items are grayed out

Depending on the ghost’s state, some items may be unavailable as described below. This is not a malfunction.

- **When opening the menu of a ghost started temporarily via SSTP or a similar method**<br>
  “Calendar”, “SSP messenger”, and “NTP time sync” are unavailable.<br>
  To keep the ghost running normally, use “Keep temporarily started ghost”.
- **While the ghost is minimized or not accepting input (restriction mode)**<br>
  In addition to the above, “Address bar”, “Check for SSP updates”, and “Reload ghost” are also unavailable.
- **Other cases**<br>
  “SSP messenger” is unavailable while “Use IP Messenger compatibility mode” is off in “[IM](../config/im.md)” in Preferences.<br>
  “Keep temporarily started ghost” is only available for temporarily started ghosts.

## Item descriptions

### Calendar

Opens the schedule management tool included with SSP.<br>
Selecting it again while it is open closes the calendar (the item is checked while it is open).<br>
Shortcut key: Ctrl - D<br>
⇒ For details, see the “[Calendar](calendar/index.md)” page.

### SSP messenger

Opens the messenger function included with SSP.<br>
To use it, turn on “Use IP Messenger compatibility mode” in “[IM](../config/im.md)” in Preferences (it is off by default).<br>
Shortcut key: Ctrl - M<br>
⇒ For details, see the “[SSP messenger](sspim/index.md)” page.

### NTP time sync

Contacts an external server to check your computer’s clock and correct it if necessary.<br>
Recent operating systems appear to synchronize the clock automatically. Use this if you need to set it manually or are using an older OS.

When selected, the ghost starts by saying it is contacting the server, then reports how far the clock was off when the result is available.<br>
If the connection fails, the ghost tells you so.<br>
Whether the clock is actually changed depends on the ghost’s response (some ghosts ask for confirmation, while others only report the result).

- Changing the clock requires OS administrator privileges. If you do not have them, a confirmation dialog (UAC) may appear. “SSP Helper” shown in this dialog is a helper program included with SSP. For details, see “[About SSPH (SSP Helper)](../about/ssph.md#uacの確認画面が出るとき)”.
- You can set the server to use in “[Connection (1)](../config/conn1.md)” in Preferences. You can also configure automatic clock synchronization at regular intervals in the same place. When performed automatically, the clock is corrected without a conversation with the ghost.
- Depending on settings such as the permitted network connection times, a dialog may ask for permission to connect before proceeding.
- Depending on your environment, this may be disabled or have no effect.

### Explorer

Opens Explorer for managing ghosts, balloons, shells, headlines, plugins, and more.<br>
Shortcut key: Ctrl - E<br>
⇒ For details, see the “[Explorer](explorer/index.md)” page.

### Picture viewer

Opens a viewer for displaying and making simple edits to image files.<br>
⇒ For details, see the “[Picture viewer](pictureviewer.md)” page.

### Archive viewer

Opens a viewer for displaying and making simple edits to archive files.<br>
When selected, it opens without an archive loaded. If the viewer is already open, its window is brought to the front instead of opening a new one.<br>
⇒ For details, see the “[Archive viewer](archiveviewer.md)” page.

### Backlog

Displays the backlog (speech history). You can review past conversations if you missed what was said.<br>
Shortcut key: Ctrl - B

- Each ghost has a separate history. Entries are arranged from oldest at the top to newest at the bottom. When opened, it initially shows the most recent speech.
- Each utterance appears in a speech bubble with an image of the character’s face to show who spoke. You can scroll back through a long history using the mouse wheel or scrollbar.
- Normally, it appears in a separate window. If you close and reopen it, it appears at its previous position and size. The bottom of this window shows the date and time of the latest utterance (Update : year-month-day hour:minute:second).
- If “Also integrate backlog/speech history” is on in [Window mode](windowmode.md), it appears inside the same window as the ghost. For details, see “[Integrating the backlog](windowmode.md#バックログの統合)”.

### Check for SSP updates

Immediately checks whether an SSP update is available.

- If a new version is available, a dialog displays the version and asks whether to update. Select “Yes” to proceed.
- If SSP is already up to date or the check fails, a dialog will let you know.

For more about updating SSP, see [Updating SSP](../howto/verup.md).

### Speech recognition

This is a command-based speech recognition feature that responds to specific phrases. Select it to open the Speech recognition palette.<br>
⇒ For details, see [Speech recognition](speech-recognition.md).<br>
You can configure it under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Voice synthesis

Speaks the text displayed in balloons using voice synthesis.<br>
Each time you select this item, it toggles on or off. A check mark appears next to the item while it is on. The setting is retained the next time SSP starts.<br>
⇒ For details, see [Voice synthesis](speech-synthesis.md).<br>
You can select the voice and set its speed, volume, and other options under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

### Address bar

Opens an address input box, downloads the file at the URL you enter, and attempts to install it.<br>
This is essentially the same as **dragging and dropping** a link from a browser to install the file.<br>
Use this if dragging and dropping a link does not work, for example because of browser behavior.<br>
Keyboard shortcut: Ctrl - Shift - U

### Open file

Opens a file selection dialog and attempts to open the selected file in SSP.<br>
This is essentially the same as **dragging and dropping** a file onto a ghost (if it is a ghost installation file, installation will begin).<br>
Use this if drag and drop does not work, for example in a Wine environment.<br>
Keyboard shortcut: Ctrl - O

### Select folder

Opens a folder selection dialog and attempts to open the selected folder in SSP.<br>
This is essentially the same as **dragging and dropping** a folder onto a ghost.<br>
Use this if drag and drop does not work, for example in a Wine environment.<br>
Keyboard shortcut: Ctrl - F

### Clear ghost cache

Clears the ghost cache from memory. This also tidies up the memory used by SSP.<br>
The cache is managed automatically, so you do not normally need to use this.<br>
Use it if memory consumption becomes excessive, for example after switching between many ghosts over a long period.<br>
Ghosts cleared from the cache will not benefit from caching the next time they start, so they will take a little longer to load.

!!! tip "ヒント"

    When multiple ghosts are running and you switch or close only some of them, the ghost cache keeps their information in memory for a while to save time if you start them again.<br>
    You can configure it under [Ghost (1)](../config/ghost.md#ゴーストキャッシュ制御) in Preferences.

### Clean up/update FMO

Cleans up and updates the SSP information used to coordinate with other applications. Invalid information is removed, and the information is updated to reflect what is currently running.<br>
You normally do not need to use this when using SSP on its own.<br>
When using SSP alongside other applications that use SSTP communication, this may help resolve problems such as SSTP messages not being delivered correctly.

### Reload runtime information

Reloads all files for loaded ghosts, balloons, headlines, plugins, and so on.<br>
Use this to reflect changes after directly moving or deleting files while SSP is running.<br>
This is equivalent to using File→Reload for every type in [Explorer](explorer/index.md).

### Reload ghost

Reloads the running ghost. This is the same as selecting the currently running ghost again from the Change ghost menu.<br>
Use this to apply changes after directly editing a ghost's files.

### Keep temporarily started ghost

Fully loads a ghost that was started temporarily by an SSTP request or similar instruction and keeps it running.<br>
The ghost will enter the same state as when started normally, its startup talk will begin, and the menu functions will become available.<br>
This item can only be selected for a temporarily started ghost.<br>
Keyboard shortcut: Ctrl - K

### Reset shell position

Returns the display positions of the ghost whose menu is open to their initial startup positions. This applies to all characters in that ghost, including the main and secondary characters.<br>
This may help bring a ghost back if it has moved off-screen.<br>
Keyboard shortcut: Ctrl - Shift - F12

### Reset balloon positions

Resets the balloon positions for the ghost whose menu is open. Balloons that have been moved by dragging return to their default positions relative to each character.<br>
This may help recover balloons that have moved off-screen.<br>
Shortcut key: Ctrl - Shift - F10

### Close balloons

Forcibly closes the balloons of all characters belonging to the ghost whose menu is open.<br>
You can also use the [shortcut key](shortcut.md) "Ctrl-Shift-Del".<br>
However, balloons may not close while the ghost is talking, displaying choices, or waiting for input.
