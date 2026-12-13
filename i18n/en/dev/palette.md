# Developer help: Development palette

This dialog brings together switches for settings and buttons for launching tools useful for development.<br>
It is useful for developing balloons and shells as well as ghosts.

![Diagram of the development palette](../assets/screenshots/dev/palette/palette.svg){ width="320" }

## How to open it

When “Enable developer features” is on in Preferences under “[General](../config/ippan.md),” you can open it from “[Utilities](../functions/index.md)→Development palette” in the right-click menu. The shortcut is Ctrl - Shift - D.<br>
It cannot be selected for a temporarily launched ghost.

The palette opens separately for each ghost. The window title includes the ghost's name.<br>
If you exit SSP with the palette open, it will open again the next time you launch that ghost.

Most settings in this palette are saved per ghost. The checkboxes and ordering in “[Surface test](#サーフィステスト)” and “[Virtual change of current time](#現在時刻の仮想的変更)” are SSP-wide settings.

## Checkboxes

### Show collision regions

The checkbox cycles through three states.

- **Checked**<br>
  Displays collision regions with their names.
- **Partially checked**<br>
  Displays only the regions, without their names. Use this when region outlines and names overlap and are difficult to read.
- **Unchecked**<br>
  Displays nothing.

The overlapping outlines also give some indication of the stacking order of collision regions (regions underneath cannot be touched).<br>
In addition to rectangles, polygonal and circular collision regions are also supported.

### Balloon test mode

When enabled, a dedicated “Balloon test” palette opens so you can check balloon display. The test runs while this palette is open.<br>
The test ends if you clear the checkbox, press “End test” on the palette, or close the palette.

![Balloon test palette](../assets/screenshots/dev/palette/balloontest.svg){ width="320" }

The two “Test items” at the top of the palette can be used together. Your selections are saved for the next time you open it. Initially, only “Display test” is enabled.

- **Display test (dummy display and sample text)**<br>
  Displays the following in the selected characters' balloons. Use these to adjust display positions and sizes.
  - Sample text: A character ruler (80 half-width or 40 full-width characters) and line numbers, two choices, an anchor, and text in the disabled color. Selecting a choice or anchor sends the same event to SHIORI as a normal selection.
  - Update progress display: Dummy values are shown (128/256, message “Test”).
  - Looping animation of the online marker (using `online*.png`)
  - Scroll arrows (`arrow0.png` and `arrow1.png`): Both up and down arrows are always shown.
  - SSTP marker: “BalloonTestMode” appears in the message field.
- **Show rectangle (show text bounds)**<br>
  Overlays a red dotted outline around the area where balloon text is drawn. Use this with actual scripts to check whether text overflows.

The center of the palette lists the characters whose balloons can be displayed.

- Each row shows the character's number and name (`0:` Sakura side, `1:` Unyuu side, …), and the balloon number used by that character. The Sakura and Unyuu sides are listed even if they do not yet have windows.
- The balloons of checked characters are included in the display test. Initially, the Sakura and Unyuu sides and any characters currently visible are checked. The checkbox states are also saved.
- Select a row to choose a balloon number available to that character from “Balloon number for selected character” below the list (the n in `\b[n]`; an even number). The available numbers are taken from the balloon definition. When you select one, the display is refreshed with that balloon.

Press “Redisplay sample text” to show the sample text again.<br>
While the display test is off, the list, balloon number selection, and “Redisplay sample text” are unavailable.<br>
Switching or reloading the shell or balloon rebuilds the list and redisplays the sample text.

### SERIKO wait adjustment

When enabled, an input box opens where you can change the shell animation wait time as a percentage.<br>
At 100%, frames advance using the wait times specified in the animation. The allowed range is 1–5000; values outside this range are corrected to the nearest limit.<br>
Turning it off resets the value to 100%. The checkbox is checked while the wait time is set to anything other than 100%.<br>
This can be used to check for invalid frames in fast animations with many frames.

### Check for updates only

When enabled, a network update triggers update events but does not actually overwrite files. A notification balloon appears on each update to indicate this.<br>
In addition to preventing files under development from being overwritten by an accidental update, this can be used to test update event behavior.

### Change SHIORI Sender

When ON, an input box opens where you can change the sender name SSP uses when communicating with SHIORI (the value of the `Sender` header in SHIORI requests).<br>
The input box provides examples: `embryo` for the original Ukagaka (Materia), `crow` for CROW, and the default blank value. Entering `ssp` or confirming with the field blank restores the unchanged state.<br>
Turn it OFF to disable the setting.

### Enable SHIORI call log

When ON, exchanges between SSP and SHIORI are recorded and written to `ssp_shiori_log.txt` in the folder containing SHIORI (usually the ghost's `ghost\master` folder).<br>
For each exchange, the date and time, request to SHIORI, response from SHIORI, and call duration (`***CallTime`, in milliseconds) are appended.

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

Each time you turn this ON in the palette, the previous log is cleared before recording starts. If you restart the ghost while it is still ON, the log is not cleared and new entries are appended.<br>
Be careful not to include the log in update files.<br>
Also note that if you leave logging on continuously, the file can become quite large before you notice.

### Enable SHIORI internal logging

The ON/OFF state is communicated through the SHIORI event "[`enable_log`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_log)".<br>
This allows SHIORI to use that information to turn its own logging feature ON or OFF.<br>
This checkbox is available only when the following "Enable SHIORI debugging" option is ON.<br>
You can open the log file written by SHIORI itself from "SHIORI LOG" under "[Open/Run](#開く実行)".

### Enable SHIORI debugging

When ON, SHIORI receives debugging events. The ON/OFF state is communicated through the SHIORI event "[`enable_debug`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_debug)".<br>
When OFF, SSP does not send debugging events such as `enable_log` and `log_file` to SHIORI because of the security risks.<br>
Note that some SHIORI debugging features do not work unless this is ON.

### Disable automatic switching

When ON, SSP's [automatic switching feature](../config/ghost.md#ゴースト自動切換) is disabled for that ghost. This has the same effect as "Do not switch automatically" under "[Folder](../config/folder.md#フォルダ個別設定)" in Preferences, but only for that ghost.<br>
During development, you will often leave a ghost running, so this prevents it from being switched unexpectedly.

### Disable automatic checks

When ON, automatic RSS/headline and mail checks do not occur while that ghost is running, regardless of the settings. This has the same effect as "Do not automatically check headlines, mail, etc." under "Per-folder settings".

### Disable automatic updates

When ON, [automatic updates at startup](../config/ghost.md#ネットワーク更新) are disabled for that ghost. This has the same effect as "Do not update automatically at startup" under "Per-folder settings".<br>
This helps prevent accidents such as an update overwriting the data of a ghost under development.

### Do not exit on the `\-` tag

When ON, `\-` (the command to exit the ghost) is ignored if it appears in a running script for that ghost. A notification balloon appears when it is ignored.<br>
Besides preventing a ghost under development from exiting unexpectedly, this can be used to test talk containing `\-`.<br>
This setting is not saved. It returns to off when the ghost is restarted.

## Buttons

### Script input

Opens the SEND box, where you can enter and directly execute Sakura Script.<br>
Note that you cannot enter the dictionary syntax used by individual SHIORI implementations.<br>
The shortcut key is Ctrl - S.

### Surface test

Opens a dialog for performing various tests on shell behavior. The shortcut key is Ctrl - T.<br>
The window title shows the names of the shell in use and the ghost.

![Surface test diagram](../assets/screenshots/dev/palette/surfacetest.svg){ width="420" }

There are 4 lists in the center of the dialog.

- **WND**<br>
  Select the scope to operate on (`\0`, `\1`, `\p[2]`...). The list contains `0(h)`, `1(u)`, and `2` through `15`.
- **Surface**<br>
  Lists the recognized surfaces. Selecting a surface here switches the display of the scope selected in WND to that surface.<br>
  The numbers next to Surface above the list show (the number of surfaces defined in surfaces.txt / the total including image-only surfaces without definitions).<br>
  Surfaces that have an image but no definition in `surfaces.txt` have a `*` at the end.<br>
  If the shell has a `surfacetable.txt` file (a development aid containing surface names and categories), the names written there are also displayed. If `surfacetable.txt` contains `option,DisableNoDefineSurfaces`, surfaces defined in neither `surfaces.txt` nor `surfacetable.txt` are not listed. For details, see "[surfacetable.txt](https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfacetable.html)" in UKADOC.<br>
  When "Script" is on, surface aliases are also listed in the form `別名 [ALIAS->番号,…]`.
- **ID**<br>
  Lists the IDs of animations defined for the selected surface. Selecting one runs that ID's animation while the surface is displayed. Entries are shown in the form `ID:別名(種類)`. The types are `ONCE` `ALWY` `BIND` `TALK` `STARTTALK` `ENDTALK` `YENE` `RAND` `PRDC`; when there are multiple types, their initials are separated by commas.<br>
  The information next to ID above the list shows the total and sort order (asc/desc).
- **COL**<br>
  Lists the IDs and names of hit regions defined for the selected surface. Regions defined within an animation have an `A` before the ID.<br>
  The information next to COL above the list shows the total and sort order (asc/desc/none).

Press "▼" at the bottom left to open a menu with the following items.

- **Copy Surface List**<br>
  Copies all recognized numbered surfaces to the clipboard in the form "`surface**`", separated by line breaks.
- **ID Multi Select**<br>
  Allows you to select multiple entries in the ID list. A "GO" button appears, allowing you to run the animations for the selected IDs at once.
- **Sort by Name**<br>
  Sorts the surfaces by name.
- **Reverse Sort**<br>
  Reverses the order of the surfaces.

Next to it, the total size and number of loaded image files are shown (`〇 KB/〇 Files.`).

Further to the right are 3 checkboxes.

- **Sort**<br>
  When on, the Surface list is sorted by number (ascending). When off, it follows the order in `surfaces.txt`. It is on by default.
- **Copy**<br>
  When on, each time you select a surface or animation, a script to switch to it is copied to the clipboard (for example, `\0\s[1]` to set `\0` to surface1, or `\0\s[1]\i[0]` when an ID is also selected).
- **Script**<br>
  When on, the selection is executed as a script (in the form `\0\s[1]\i[0]\e`). When off, the shell display is switched directly without using a script. It is on by default.

These checkbox and sorting settings are saved across SSP.

### Show error log

Displays a history list of reported errors.<br>
For details, see the [Script log](scriptlog.md#エラーログ) page.

### Virtual current time

When you set a time, SSP virtually replaces its current date and time with the specified date and time.<br>
This lets you test ghost behavior that varies by date and time without changing the OS clock.

![Virtual current time](../assets/screenshots/dev/palette/timemachine.svg){ width="340" }

- **Target time**<br>
  Enter the date and time to use.
- **Current time**<br>
  The date and time in SSP. It updates every second. While the time is replaced, `<<` appears at the end if it is shifted into the past, or `>>` if it is shifted into the future.
- **System time**<br>
  The actual date and time of the OS.
- **Apply**<br>
  Sets SSP's current date and time to the date and time in "Target time". The clock does not stop; it continues from that time.
- **Reset**<br>
  Stops replacing the time and restores SSP's date and time to the OS time. This button is unavailable when the time is not being replaced.

This setting affects all of SSP, not just the ghost whose palette is open.<br>
The replacement is remembered, so it remains in effect after you exit and restart SSP. If you exit with this window open, it will also reopen the next time SSP starts.<br>
If SSP starts with a replacement still in effect, a notification balloon explains how to disable it from the developer palette if you want to restore the normal time.

You can also use the SSP startup option `--time-shift` to specify an offset at startup. See [Startup options](../functions/option.md).

### SERIKO Inspector

Displays the shell definition in a tree view.<br>
For each surfaceID, the tree branches into element, collision, and animation nodes, then into nodes for their respective IDs, and then into their components, making the structure of the shell definition easy to understand at a glance.

The **Dump** button at the bottom right opens a file save dialog, allowing you to output a text file (named `SERIKO.txt` by default) that represents the structure using tab indentation.<br>
Use "[+]Expand" and "[-]Collapse" at the bottom left to expand or collapse the entire tree.

### Reload

Reloads the item selected from the menu.<br>
Use this when you have modified, added, or deleted files during development.

- **BALLOON**<br>
  Reloads the balloon.
- **SHIORI**<br>
  Reloads SHIORI. This can only be selected when SHIORI is loaded.
- **MAKOTO**<br>
  Reloads MAKOTO. This can only be selected when the ghost or shell has MAKOTO.
- **GHOST**<br>
  Reloads the ghost.
- **SHELL**<br>
  Reloads the shell.
- **ICON**<br>
  Reloads the task tray icon.

### Open/Execute

Opens or executes the item selected from the menu.

- **BALLOON**<br>
  **GHOST**<br>
  **SHELL**<br>
  Opens the folder for the currently used balloon, ghost (the `ghost\master` folder), or shell, respectively.<br>
  Use these when you need to open the respective folders, which is often necessary during development.
- **SHIORI LOG**<br>
  Opens the log file written by SHIORI itself. The file location is given by SHIORI in the resource "[`log_path`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html#log_path)". This cannot be selected if SHIORI does not provide a location.<br>
  The `ssp_shiori_log.txt` recorded by SSP is created using the [Enable SHIORI call log](#shiori呼出ログ有効) option described above and cannot be opened from here.
- **Git Update**<br>
  **Git Commit**<br>
  **Git Log**<br>
  **Git Revert**<br>
  **Git Export**<br>
  You can use these to operate the version control tool configured under [External applications](../config/extprog.md) in Preferences. The items are labeled "Git" when the ghost's folder is managed by Git, or "SVN" when it is managed by Subversion. For folders not under version control, they appear grayed out, such as "(VCS Update)". These items do not appear if no version control tool is configured.
- **Test Update Event:Normal**<br>
  **Test Update Event:None**<br>
  **Test Update Event:Error**<br>
  **Test Update Event:Normal w/balloon**<br>
  Lets you test update event behavior using fictional update contents, even when there is no actual update. When you select one, you are asked for the number of fictional update files.<br>
  **Normal** simulates an update where files were found and the update completed successfully.<br>
  **None** simulates an update where no update files were found.<br>
  **Error** simulates an update interrupted by an error (md5 mismatch).<br>
  **Normal w/balloon** simulates a successful balloon update alongside the ghost update. [Depending on Preferences](../config/ghost.md), the balloon may also be updated when the ghost is updated.
- **delete.txt Check**<br>
  Checks which files would be deleted according to `delete.txt` in the ghost's folder. Nothing is actually deleted. The results appear in the update log.<br>
  For how to write `delete.txt`, see [delete.txt](https://ukatech.shillest.net/ukadoc-spec/descript_install.html#delete.txt) in UKADOC.
- **Update Full Check**<br>
  Runs a network update through to completion without applying the files. It retrieves all update files, checks their md5 values, and outputs the results to the update log. The ghost's files are not updated. Use this to check that an update works before publishing its files.
- **Dump Surface**<br>
  Opens a dialog for exporting surface images to files.

  - **Target character ID**<br>
    Select the character to export by number (`\0` = 0, `\1` = 1, `\p[2]` = 2, …).
  - **Surface list to dump**<br>
    Specify the surface numbers to export using commas and hyphens. "0-10,12,15" means numbers 0 through 10, 12, and 15. Press "Get current surface" to enter the surface currently displayed by the target character.
  - **Filename prefix**<br>
    The string to add to the beginning of the output image filenames. If omitted, it defaults to `surface`, producing names such as `surface0.png`.
  - **Output folder**<br>
    Choose a folder using "Select folder". You can open it using "Open in Explorer".
  - **Discard image data at top-left 0,0**<br>
    This is the same setting as "zero-position cropping" in the Sakura Script `\![execute,dumpsurface]`.

  The output and the meanings of the options are the same as for `\![execute,dumpsurface]`. See [`\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト]`](https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html#bang-execute-dumpsurface-ID-prefix-ID-ID) in UKADOC.
- **Send Shiori Request**<br>
  Opens the "Send SHIORI Request..." window, where you can send the full text of a request directly to SHIORI.

  - In the upper input field, write a request such as `GET SHIORI/3.0`, including its headers.
  - **Character encoding selection (bottom left)**<br>
    The character encoding used to send the text in the input field to SHIORI. The selected encoding is remembered. If left on automatic detection, the request is sent using the encoding used by that SHIORI.
  - **Parse Response**<br>
    When on, interprets SHIORI's response and executes its `Value` as a script. When off, only sends the request and does not use the response.
  - **Send**<br>
    Sends the request.
  - **Close**<br>
    Closes the window.

  Use this to invoke and test SHIORI events with any content you choose, regardless of SSP's current state. If you exit SSP with the window open, it will reopen the next time you start that ghost.
