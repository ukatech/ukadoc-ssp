# Options: Advanced settings

This page explains the Advanced settings page in the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

This page contains experimental settings and fine-tuning options that do not appear on other pages. The default settings are normally sufficient.

## Changing settings

Click a cell in the Value column to edit its value (you can also select a row and press **Enter** or **F2**).

- For boolean options (true / false), select a value from the list.
- For numeric options, enter a number or use the arrows to increase or decrease it. Values outside the range are clamped to the range. Leave the field blank to restore the default.

The names in the Option column are the key names used when the settings are saved to the configuration file.

## Options

- **Desktop.SnapOffset**<br>
  Sets the distance at which a character window snaps to the edge of a monitor (the edge of the work area) when dragged toward it. The unit is pixels, the range is 0–100, and the default is 8.<br>
  The distance applies at a display scale (DPI) of 100% and increases automatically at higher scaling.
- **Desktop.SnapOffsetChar**<br>
  Sets the distance at which a character window snaps to another character when dragged toward it. The units and scaling work the same way as Desktop.SnapOffset; the range is 0–100 and the default is 5.
- **DontSaveWndPos**<br>
  If true, windows always appear in their default positions instead of their previous positions. This applies to character windows and windows that display ghosts together in a single window, among others.<br>
  The default is false. When SSP is launched from a read-only location such as a CD, this option behaves as if it were true regardless of its setting.
- **calendar.notify.minutes**<br>
  Sets how many minutes before a Calendar event starts the ghost is notified. The unit is minutes, the range is 0–10080 (1 week), and the default is 5.<br>
  If an event has its own notification time (such as an event registered by the Schedule sensor or a ghost), that time takes precedence.<br>
  ⇒For information about event notifications, see the [Calendar](../functions/calendar/index.md) page.
