# Developer help: Development palette

This dialog brings together switches for settings useful during development and buttons for launching tools.<br>
It is useful for developing balloons and shells as well as ghosts.

![Diagram of the development palette](../assets/screenshots/dev/palette/palette.svg){ width="320" }

## How to open it

When “Enable developer features” is enabled under “[General](../config/ippan.md)” in Preferences, you can open it from “[Utilities](../functions/index.md)→Development palette” in the right-click menu. The shortcut is Ctrl - Shift - D.<br>
It cannot be selected for a temporarily launched ghost.

A separate palette opens for each ghost. The ghost’s name appears in the window title.<br>
If you exit SSP with the palette open, it will open again the next time you launch that ghost.

Most settings in this palette are saved per ghost. Only “[Virtual change of current time](#現在時刻の仮想的変更)” is an SSP-wide setting.

## Checkboxes

### Show hit regions

The checkbox cycles through three states.

- **Checked**<br>
  Displays hit regions with their names.
- **Partially checked**<br>
  Displays only the regions, without their names. Use this when overlapping region outlines and names make them difficult to see.
- **Unchecked**<br>
  Displays nothing.

The way the outlines overlap gives some indication of the regions’ stacking order (regions underneath cannot be touched).<br>
In addition to rectangles, polygons, circles, and other shapes are supported.

### Balloon test mode

When enabled, this opens a dedicated “Balloon test” palette for checking balloon display. The test runs while this palette is open.<br>
To end the test, clear the checkbox, press “End test” on the palette, or close the palette.

![Balloon test palette](../assets/screenshots/dev/palette/balloontest.svg){ width="320" }

The two “Test items” at the top of the palette can be used together. Your selections are saved for the next time you open it. Initially, only “Display test” is enabled.

- **Display test (dummy display and sample text)**<br>
  Displays the following in the selected characters’ balloons. Use this to adjust display positions and sizes.
  - Sample text: a character ruler (80 half-width or 40 full-width characters) and line numbers, two choices, an anchor, and text in the disabled color. Selecting a choice or anchor sends the same event to SHIORI as a normal selection.
  - Update progress display: dummy values (128/256 and the message “Test”) are shown.
  - Looping animation of the online marker (using `online*.png`)
  - Scroll arrows (`arrow0.png` and `arrow1.png`): both up and down arrows are always shown.
  - SSTP marker: “BalloonTestMode” appears in the message field.
- **Show rectangle (show text bounds)**<br>
  Overlays a red dotted outline around the area where balloon text is drawn. Use this to check whether text overflows when running an actual script.

The center of the palette lists the characters whose balloons can be displayed.

- Each row shows the character’s number and name (`0:` for the Sakura side, `1:` for the Unyu side, …), followed by the balloon number used by that character. The Sakura and Unyu sides are listed even if they do not yet have windows.
- The balloons of checked characters are included in the display test. Initially, the Sakura and Unyu sides and any currently visible characters are checked. The checked states are also saved.
- Select a row to choose a balloon number available to that character (n in `\b[n]`, an even number) from “Balloon number for selected character” below the list. The available numbers are taken from the balloon definition. Selecting a number redisplays the balloon using that number.

Press “Redisplay sample text” to display the sample text again.<br>
While the display test is off, the list, balloon number, and “Redisplay sample text” are unavailable.<br>
When you switch or reload the shell or balloon, the list is rebuilt and the sample text is displayed again.

### Adjust SERIKO wait

When enabled, an input box opens where you can change the shell animation wait as a percentage.<br>
At 100%, frames advance at the configured wait. The permitted range is 1–5000; values outside this range are changed to the nearest permitted value.<br>
Turning it off restores the wait to 100%. The checkbox remains checked while the wait is set to anything other than 100%.<br>
This can be used to check for invalid frames in fast animations or animations with many frames.

### Check for updates only

When enabled, a network update triggers update events but does not actually overwrite files. A notification balloon explaining this appears on each update.<br>
In addition to preventing accidental updates from overwriting files under development, this can be used to test update event behavior.

### Change SHIORI Sender

When enabled, an input box opens where you can change the sender name SSP uses when identifying itself to SHIORI (the value of the `Sender` header in SHIORI requests).<br>
The input box guidance gives examples: `embryo` for the original Ukagaka (Materia), `crow` for CROW, and a blank field for the default. Enter `ssp` or confirm with the field blank to return to the unchanged state.<br>
Turning it off disables the setting.

### Enable SHIORI call log

When enabled, communication between SSP and SHIORI is recorded and written to `ssp_shiori_log.txt` in the folder containing SHIORI (usually the ghost's `ghost\master` folder).<br>
For each exchange, the date and time, request to SHIORI, SHIORI's response, and call duration (`***CallTime`, in milliseconds) are appended.

```
=========================================================
2026/12/13 09:41:05.123

-----send------------------------
GET SHIORI/3.0
Charset: Shift_JIS
Sender: SSP
SecurityLevel: local
ID: OnSecondChange
Reference0: 193
Reference1: 0
Reference2: 0
Reference3: 1
Reference4: 0


-----response--------------------
***CallTime:2msec.
SHIORI/3.0 204 No Content
Charset: Shift_JIS
```

Each time you enable this in the palette, the previous log is cleared before recording starts. If you restart the ghost while it is still enabled, recording continues without clearing the log.<br>
Be careful not to include the log in update files.<br>
Also, be aware that leaving logging enabled indefinitely can result in a very large file before you notice.

### Enable SHIORI internal logging

SHIORI is notified of the ON/OFF state through the SHIORI event "[`enable_log`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_log)".<br>
This lets SHIORI use that information to control whether its own logging is enabled or disabled.<br>
This checkbox is available only when "Enable SHIORI debugging" below is enabled.<br>
You can open the log file written by SHIORI itself through "SHIORI LOG" under "[Open/Run](#開く実行)".

### Enable SHIORI debugging

When enabled, SHIORI receives debugging events. SHIORI is notified of the ON/OFF state through the SHIORI event "[`enable_debug`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_debug)".<br>
When disabled, SSP does not send debugging events such as `enable_log` and `log_file` to SHIORI, because they pose a security risk.<br>
Note that some SHIORI debugging features require this setting to be enabled.

### Disable automatic switching

When enabled, SSP's [automatic ghost switching](../config/ghost.md#ゴースト自動切換) is disabled for that ghost. This has the same effect as "Do not switch automatically" under "[Folder](../config/folder.md#フォルダ個別設定)" in Preferences, but applies only to that ghost.<br>
During development, you may often leave a ghost running, so this prevents it from being switched unexpectedly.

### Disable automatic checks

When enabled, automatic RSS/headline and mail checks do not occur while that ghost is running, regardless of other settings. This has the same effect as "Do not automatically check headlines, mail, etc." under "Individual folder settings".

### Disable automatic updates

When enabled, [automatic updates at startup](../config/ghost.md#ネットワーク更新) are disabled for that ghost. This has the same effect as "Do not update automatically at startup" under "Individual folder settings".<br>
This helps prevent accidents such as an update overwriting the data of a ghost under development.

### Do not quit on the `\-` tag

When enabled, the ghost ignores `\-` (the command to quit the ghost) if it appears in a running script. A notification balloon appears when the command is ignored.<br>
This prevents a ghost under development from quitting unexpectedly and can also be used to test talk containing `\-`.<br>
This setting is not saved. It returns to off when the ghost is restarted.

## Buttons

### Script input

Opens the SEND box, where you can enter and directly execute Sakura Script.<br>
Note that the input is not in the dictionary syntax used by individual SHIORIs.<br>
The keyboard shortcut is Ctrl - S.

### Surface test

Opens a dialog for performing various tests of shell behavior. The keyboard shortcut is Ctrl - T.<br>
The window title shows the names of the current shell and ghost.

![Surface test diagram](../assets/screenshots/dev/palette/surfacetest.svg){ width="420" }

There are 4 lists in the center of the dialog.

- **WND**<br>
  Selects the scope to operate on (`\0`, `\1`, `\p[2]`...). The list contains `0(h)`, `1(u)`, and `2` through `15`.
- **Surface**<br>
  Lists the recognized surfaces. Selecting a surface here changes the display of the scope selected in WND to that surface.<br>
  The numbers next to Surface above the list show (the number of surfaces defined in surfaces.txt / the total number including image-only surfaces without definitions).<br>
  Image-only surfaces without definitions have an `*` at the end. When "Hide when the surface does not exist" under "[Development/Other](../config/dev.md)" in Preferences is enabled, undefined surfaces are not listed.<br>
  When "Script" is enabled, surface aliases are also listed in the form `別名 [ALIAS->番号,…]`.
- **ID**<br>
  Lists the IDs of animations defined for the selected surface. Selecting one runs the animation with that ID while the surface is displayed. Entries are shown in the form `ID:別名(種類)`. Types are `ONCE` `ALWY` `BIND` `TALK` `STARTTALK` `ENDTALK` `YENE` `RAND` `PRDC`; when there are multiple types, their initials are separated by commas.<br>
  The numbers next to ID above the list show the total count and sort order (asc/desc).
- **COL**<br>
  Lists the IDs and names of collision regions defined for the selected surface. Regions defined within an animation have an `A` before their ID.<br>
  The numbers next to COL above the list show the total count and sort order (asc/desc/none).

Press "▼" at the bottom left to open a menu with the following items.

- **Copy Surface List**<br>
  Copies the numbered surfaces among all recognized surfaces to the clipboard, one per line, in the form "`surface**`".
- **ID Multi Select**<br>
  Allows you to select multiple entries in the ID list. A "GO" button appears, letting you run the animations for the selected IDs at once.
- **Sort by Name**<br>
  Sorts the surfaces by name.
- **Reverse Sort**<br>
  Reverses the order of the surfaces.

Next to it are the total size and number of loaded image files (`〇 KB/〇 Files.`).

Further to the right are 3 checkboxes.

- **Sort**<br>
  When enabled, the Surface list is sorted by number in ascending order. When disabled, it follows the order in `surfaces.txt`. It is enabled by default.
- **Copy**<br>
  When enabled, each time you select a surface or animation, a script to switch to it is copied to the clipboard (for example, `\0\s[1]` to set `\0` to surface1, or `\0\s[1]\i[0]` when an ID is also selected).
- **Script**<br>
  When enabled, the selected content is executed as a script (in the form `\0\s[1]\i[0]\e`). When disabled, the shell display is changed directly without using a script. It is enabled by default.

These checkbox and sort settings are saved across SSP.

### Show error log

Displays a history list of reported errors.<br>
For details, see the [Script log](scriptlog.md#エラーログ) page.

### Virtual current time change

Set a date and time to virtually replace the current date and time recognized by SSP.<br>
This lets you test ghost behavior that varies by date and time without changing the OS clock.

![Virtual current time change](../assets/screenshots/dev/palette/timemachine.svg){ width="340" }

- **Target time**<br>
  Enter the replacement date and time.
- **Current time**<br>
  This is the date and time within SSP. It is updated every second. While the time is being replaced, `<<` is appended if it is shifted into the past, or `>>` if it is shifted into the future.
- **System time**<br>
  This is the actual date and time of the OS.
- **Apply**<br>
  Sets SSP's current date and time to the Target time. The clock does not stop; it continues running from that date and time.
- **Reset**<br>
  Stops replacing the time and restores SSP's date and time to the OS time. This button is unavailable when the time is not being replaced.

This setting affects all of SSP, not just the ghost whose palette is open.<br>
The replacement time is saved, so it remains in effect after you exit and restart SSP. If you exit with this window open, it will also reopen at the next startup.<br>
If SSP starts with a replacement time still in effect, a notification balloon tells you to disable it from the developer palette if you want to restore the normal time.

You can also specify a time difference at startup with the SSP launch option `--time-shift`. See [Launch options](../functions/option.md).

### SERIKO Inspector

Displays the shell definition in a tree view.<br>
For each surfaceID, the tree branches into element, collision, and animation nodes, then into nodes for their respective IDs, then into their components, and so on, making the structure of the shell definition easy to understand at a glance.

Use the **Dump** button at the bottom right to open a file save dialog and export a text file representing the structure with tab indentation (the default file name is `SERIKO.txt`).<br>
Use "[+]Expand" and "[-]Collapse" at the bottom left to expand or collapse the entire tree.

### Reload

Reloads the item selected from the menu.<br>
Use this when you modify, add, or delete files during development.

- **BALLOON**<br>
  Reloads the balloon. Available only when SHIORI is loaded.
- **SHIORI**<br>
  Reloads SHIORI. Available only when SHIORI is loaded.
- **MAKOTO**<br>
  Reloads MAKOTO. Available only when the ghost or shell has MAKOTO.
- **GHOST**<br>
  Reloads the ghost.
- **SHELL**<br>
  Reloads the shell.
- **ICON**<br>
  Reloads the task tray icon.

### Open/Run

Opens or runs the item selected from the menu.

- **BALLOON**<br>
  **GHOST**<br>
  **SHELL**<br>
  Opens the folders for the balloon, ghost (the `ghost\master` folder), and shell currently in use, respectively.<br>
  Use these when you need to open the folders frequently during development.
- **SHIORI LOG**<br>
  Opens the log file written by SHIORI itself. The file location is the one returned by SHIORI in the resource "[`log_path`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html#log_path)". This option is unavailable if no location is returned.<br>
  The `ssp_shiori_log.txt` recorded by SSP is created using the previously mentioned [Enable SHIORI call log](#shiori呼出ログ有効) option and cannot be opened from here.
- **Git Update**<br>
  **Git Commit**<br>
  **Git Log**<br>
  **Git Revert**<br>
  **Git Export**<br>
  Use these options to operate the version control tool configured under [External applications](../config/extprog.md) in Preferences. They are labeled "Git" when the ghost folder is managed by Git, and "SVN" when it is managed by Subversion. For unmanaged folders, they appear grayed out, as in "(VCS Update)". These items do not appear if no version control tool is configured.
- **Test Update Event:Normal**<br>
  **Test Update Event:None**<br>
  **Test Update Event:Error**<br>
  **Test Update Event:Normal w/balloon**<br>
  Lets you test update event behavior with fictitious update data, even when there is no actual update. When you select an option, you are asked for the number of fictitious update files.<br>
  **Normal** simulates the behavior when update files are found and the update completes successfully.<br>
  **None** simulates the behavior when no update files are found.<br>
  **Error** simulates the behavior when an update is interrupted by an error (md5 mismatch).<br>
  **Normal w/balloon** simulates the shell and balloon update checks that may also be performed during an update, [depending on Preferences](../config/ghost.md).
- **delete.txt Check**<br>
  Checks which files would be deleted according to the `delete.txt` in the ghost folder. It does not actually delete anything. The results appear in the update log.<br>
  For the format of `delete.txt`, see [delete.txt](https://ukatech.shillest.net/ukadoc-spec/descript_install.html#delete.txt) in UKADOC.
- **Update Full Check**<br>
  Runs a network update through to completion without applying any files. It retrieves all update files, checks their md5 values, and writes the results to the update log. The ghost's files are not updated. Use this to check that an update works before publishing the update files.
- **Dump Surface**<br>
  Opens a dialog for exporting surface images to files.

  - **Target character ID**<br>
    Select the character to export by number (`\0` = 0, `\1` = 1, `\p[2]` = 2, …).
  - **Surface dump list**<br>
    Specify the surface numbers to export using commas and hyphens. "0-10,12,15" means 0 through 10, 12, and 15. Press "Get current surface" to enter the surface currently displayed by the target character.
  - **File name prefix**<br>
    A string to add to the beginning of each output image's file name. If omitted, it defaults to `surface`, producing names such as `surface0.png`.
  - **Output folder**<br>
    Select a folder with "Select folder". You can open it with "Open in Explorer".
  - **Discard image data at top-left 0,0**<br>
    This is the same option as "zero-position cropping" in the Sakura Script `\![execute,dumpsurface]`.

  The exported content and the meaning of the options are the same as for `\![execute,dumpsurface]`. See [`\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト]`](https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html#_!_execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト_) in UKADOC.
- **Send Shiori Request**<br>
  Opens the "Send SHIORI Request..." window, where you can send the full text of a request directly to SHIORI.

  - In the upper input field, enter a request such as `GET SHIORI/3.0`, including its headers.
  - **Character encoding selection (bottom left)**<br>
    Specifies the encoding used to send the input text to SHIORI. The selected encoding is saved. If left on automatic detection, the encoding used by that SHIORI is used.
  - **Parse Response**<br>
    When on, interprets SHIORI's response and executes its `Value` as a script. When off, only sends the request and does not use the response.
  - **Send**<br>
    Sends the request.
  - **Close**<br>
    Closes the window.

  Use this to test SHIORI events with any content you choose, independently of SSP's state. If you exit SSP with the window open, it will open again the next time you start that ghost.
