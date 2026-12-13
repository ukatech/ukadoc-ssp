# Developer help: Script log

This page explains the **Script log**.

It also covers the **Error log**, which you can switch to at the bottom left of the Script log, and the other two logs (Network and Update).

## Log window

Open it from the right-click menu under "[Utilities](../functions/index.md)→Script log". The shortcut is Ctrl - L.<br>
You can also open it with the Error log displayed by selecting "[Show error log](palette.md#エラーログを表示)" on the developer palette.

![Diagram of the log window](../assets/screenshots/dev/scriptlog/window.svg){ width="420" }

The window lists one log entry per line, with the newest at the top.

- **Time**<br>
  The time the entry was recorded. The icon on the left indicates the log type.
- **Ghost**<br>
  The name of the ghost that recorded the entry.
- **Type**<br>
  The type of entry. In the Script log, this is the source of the script; in the Error log and similar logs, it is the error level.
- **Script (Content)**<br>
  The body of the log entry.

Click a column heading to sort by that column. Click it again to reverse the order.<br>
You can also right-click a row and copy it from the menu that appears. Ctrl - C does the same thing.

### Switching log types

Select the log to display from the drop-down menu at the bottom left.

- **Script**<br>
  The [Script log](#スクリプトログ).
- **Error**<br>
  The [Error log](#エラーログ).
- **Network**<br>
  A record of SSP's network activity.
- **Update**<br>
  A record of network update activity.

When "Enable developer features" is off in Preferences under "[General](../config/ippan.md)", you cannot switch logs. Only the Error log is displayed.

### Controls at the bottom

- **Log lines**<br>
  The number of log entries to keep internally. Specify a value from 10 to 500. Each log type has its own value. The default is 50.<br>
  When this limit is exceeded, the oldest entries are deleted first.
- **Clear**<br>
  Deletes all entries in the list.
- **Copy**<br>
  Copies the contents of the selected rows to the clipboard.<br>
  You can paste them into a text file or similar location for inspection.
- **Save...**<br>
  Opens a save dialog and exports the currently displayed log type to the specified location in CSV format (the default file name is `Log.csv`).<br>
  The encoding is UTF-8 with a BOM. Each entry occupies one line, with four fields, "Time (hours:minutes:seconds)", "Ghost", "Type", and "Content", enclosed in double quotes and separated by commas. Double quotes within the content are doubled.
- **Execute**<br>
  Makes the ghost re-execute the selected log entry. This is only available in the Script log. You can also execute an entry by double-clicking its row.

## Script log

The Sakura Script received by ghosts is stored internally, up to the configured number of entries.<br>
In the Script log, you can view or save these stored scripts, or have a ghost speak them again.

The "Type" field shows the source of the script as follows.

- **Ghost(…)**<br>
  A script originating from the ghost, such as from its SHIORI. The parentheses contain whichever of `External` `Embed` `SSF` `Plugin` apply.
- **SSTP(…)**<br>
  A script sent via SSTP. The parentheses contain whichever of the following apply.
  - `Local`, `Remote`: Whether the sender is on the same computer (Local) or another computer (Remote).
  - `TempGhost`: Sent to a temporarily launched ghost.
  - `Auth`: Treated as safe.

In either case, scripts executed without passing through SHIORI's `OnTranslate` are marked with `NoTranslate`. If a plugin or similar component specifies an additional string, it is appended in the form ":string".

Executed (re-executed) scripts are not recorded in the log.<br>
If the ghost you want to execute the script is not running, the currently displayed ghost will execute it.

## Error log

Displays a history of errors that occurred while SSP was running.<br>
Use it to check error details and help resolve them.

When the same error occurs 10 times in a row, subsequent repetitions are consolidated into a single line, with the count appended to "-- similar log repeat : x".

### Error levels

The icon at the left edge of the list and the text in the "Type" field indicate the error level.<br>
Their approximate meanings are as follows.

- **![](../assets/screenshots/dev/scriptlog/4.png)Critical**<br>
  There is a serious error. It may prevent startup or cause operation to stop.<br>
  It must be fixed immediately.
- **![](../assets/screenshots/dev/scriptlog/3.png)Error**<br>
  There is an error. Operation is not proceeding as intended; for example, parts of a file that cannot be corrected may be skipped.<br>
  It must be fixed for normal operation.
- **![](../assets/screenshots/dev/scriptlog/2.png)Warning**<br>
  There is a minor error in a file or elsewhere, but SSP's internal corrections mean it is (probably) working normally.<br>
  Fix it where possible for compatibility with other baseware and to avoid situations where it "stopped working even though nothing was changed" after a change to SSP's specifications.
- **![](../assets/screenshots/dev/scriptlog/1.png)Notice**<br>
  A potential error or risk has been detected.
- **![](../assets/screenshots/dev/scriptlog/0.png)Info**<br>
  Reference information for system developers. You generally do not need to worry about it.

There is also `System`, which SSP uses to report its own activity. It is not an error.

### Error notifications

You can choose the error level at which SSP displays a balloon notification from the task tray icon under "Notify when errors of a specified level or higher occur" in Preferences under "[Development/Other](../config/dev.md)". By default, only Critical errors are reported.<br>
The first time you turn on "Enable developer features" in Preferences under "[General](../config/ippan.md)", this changes to "3.Warning".
