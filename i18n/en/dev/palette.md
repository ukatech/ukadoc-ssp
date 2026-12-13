# Developer Help: Development Palette

This dialog brings together switches for settings and buttons for launching tools useful during development.<br>
It is useful for developing balloons and shells as well as ghosts.

![Diagram of the Development Palette](../assets/screenshots/dev/palette/palette.svg){ width="320" }

## Opening the palette

When "Enable developer features" is turned on in Preferences under "[General](../config/ippan.md)", you can open it from "[Utilities](../functions/index.md)→Development Palette" in the right-click menu. The shortcut key is Ctrl - Shift - D.<br>
It cannot be selected for a temporarily launched ghost.

A separate palette opens for each ghost. The window title includes the ghost's name.<br>
If you exit SSP with the palette open, it will open again the next time you launch that ghost.

Most settings in this palette are saved per ghost. The checkboxes and ordering in "[Surface Test](#サーフィステスト)" and "[Virtual Change of Current Time](#現在時刻の仮想的変更)" are SSP-wide settings.

## Checkboxes

### Show hit regions

The checkbox cycles through three states.

- **Checked**<br>
  Displays hit regions with their names.
- **Half-checked**<br>
  Displays only the regions, without their names. Use this when region outlines and names overlap and are hard to read.
- **Unchecked**<br>
  Does not display the regions.

The overlapping outlines also give some indication of the regions' stacking order (regions underneath cannot be touched).<br>
In addition to rectangles, polygons, circles, and other hit region shapes are supported.

### Balloon test mode

When turned on, a dedicated "Balloon Test" palette opens so you can check how the balloon is displayed. The test runs while this palette is open.<br>
The test ends if you clear the checkbox, press "End Test" on the palette, or close the palette.

![Balloon Test palette](../assets/screenshots/dev/palette/balloontest.svg){ width="320" }

The two "Test Items" at the top of the palette can be used together. Your selections are saved for the next time you open it. Initially, only "Display Test" is on.

- **Display Test (dummy indicators and sample text)**<br>
  Displays the following in the selected characters' balloons. You can use them to adjust the position and size of the display.
  - Sample text: a character-width ruler (80 half-width or 40 full-width characters) and line numbers, two choices, an anchor, and text in the disabled color. Selecting a choice or anchor sends the same event to SHIORI as a normal selection.
  - Update progress display: dummy values (128/256, with the message "Test") are displayed.
  - Looping online marker animation (using `online*.png`)
  - Scroll arrows (`arrow0.png` and `arrow1.png`): both up and down arrows are always displayed.
  - SSTP marker: "BalloonTestMode" appears in the message field.
- **Show Rectangle (show text bounds)**<br>
  Overlays a red dotted outline around the area where balloon text is drawn. You can use this with actual scripts to check whether text extends beyond the bounds.

In the center of the palette is a list of characters whose balloons can be displayed.

- Each row shows a character's number and name (`0:` for the Sakura side, `1:` for the Unyuu side, and so on), and the balloon number used by that character. The Sakura and Unyuu sides are listed even if they do not yet have windows.
- The balloons of checked characters are included in the display test. Initially, the Sakura and Unyuu sides and any characters currently visible are checked. The checkbox states are also saved.
- Select a row to choose a balloon number available to that character (the n in `\b[n]`, an even number) under "Balloon Number for Selected Character" below the list. The available numbers are determined from the balloon's definitions. Selecting one redisplays the balloon using that number.

Press "Redisplay Sample Text" to display the sample text again.<br>
While Display Test is off, the list, balloon number selector, and "Redisplay Sample Text" are unavailable.<br>
When you change or reload a shell or balloon, the list is rebuilt and the sample text is displayed again.

### Adjust SERIKO wait

When turned on, an input box opens, allowing you to change the wait time for shell animations as a percentage.<br>
At 100%, frames advance using the wait times specified in the settings. The valid range is 1–5000; values outside this range are changed to the nearest valid value.<br>
Turning it off restores the wait time to 100%. The checkbox remains checked while the wait time is set to a value other than 100%.<br>
This can be used to check for invalid frames in fast animations with many frames.

### Check for updates only

When you run a network update with this turned on, update events occur, but files are not actually overwritten. A notification balloon appears each time to let you know.<br>
You can use this to prevent accidentally overwriting files under development, as well as to test the behavior of update events.

### Change SHIORI Sender

When turned on, an input box opens where you can change the sender name SSP uses to identify itself to SHIORI (the value of the `Sender` header in SHIORI requests).<br>
The input box lists examples: `embryo` for the original Ukagaka (Materia), `crow` for CROW, and a blank field for the default. Enter `ssp` or confirm with the field blank to restore the unchanged state.<br>
Turn it off to disable the setting.

### Enable SHIORI call log

When turned on, exchanges between SSP and SHIORI are recorded in `ssp_shiori_log.txt` in the folder containing SHIORI (usually the ghost's `ghost\master` folder).<br>
For each exchange, the date and time, request to SHIORI, SHIORI response, and call duration (`***CallTime`, in milliseconds) are appended.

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

Each time you turn this on in the palette, the previous log is cleared before recording begins. If you restart the ghost while it is still on, the log is not cleared and new entries are appended.<br>
Be careful not to include the log in update files.<br>
Also, if you leave logging on continuously, the file may become quite large before you notice.

### Enable SHIORI internal logging

The on/off state is communicated through the SHIORI Event "[`enable_log`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_log)".<br>
SHIORI can use this information to control whether its own logging function is turned on or off.<br>
This checkbox is available only when the next option, "Enable SHIORI debugging", is on.<br>
You can open the log file written by SHIORI itself from "SHIORI LOG" under "[Open/Run](#開く実行)".

### Enable SHIORI debugging

When turned on, SHIORI receives debugging events. The on/off state is communicated through the SHIORI Event "[`enable_debug`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_debug)".<br>
When off, SSP does not send debugging events such as `enable_log` and `log_file` to SHIORI because they pose a security risk.<br>
Note that some SHIORI debugging features will not work unless this is turned on.

### Disable automatic switching

When turned on, SSP's [automatic switching feature](../config/ghost.md#ゴースト自動切換) is disabled for that ghost. This has the same effect for that ghost as "Do not switch automatically" under Preferences → "[Folders](../config/folder.md#フォルダ個別設定)".<br>
During development, you may often leave a ghost running, so this prevents it from being switched unexpectedly.

### Disable automatic checks

When turned on, automatic RSS/headline and mail checks do not occur while that ghost is running, regardless of other settings. This has the same effect as "Do not automatically check headlines, mail, etc." under "Per-folder settings".

### Disable automatic updates

When turned on, [automatic updates at startup](../config/ghost.md#ネットワーク更新) are disabled for that ghost. This has the same effect as "Do not update automatically at startup" under "Per-folder settings".<br>
This helps prevent accidents such as an update overwriting data for a ghost in development.

### Do not exit on the `\-` tag

When turned on, the ghost ignores `\-` (the command to exit the ghost) if it appears in a running script. A notification balloon appears when it is ignored.<br>
Besides preventing a ghost in development from exiting unexpectedly, this is useful for testing talk that includes `\-`.<br>
This setting is not saved. It returns to off when you restart the ghost.

## Buttons

### Script input

Opens the SEND box, where you can enter Sakura Script and run it directly.<br>
Note that you cannot use the dictionary syntax of individual SHIORI here.<br>
The keyboard shortcut is Ctrl - S.

### Surface test

Opens a dialog for performing various tests of shell behavior. The keyboard shortcut is Ctrl - T.<br>
The window title shows the names of the current shell and ghost.

![Surface test diagram](../assets/screenshots/dev/palette/surfacetest.svg){ width="420" }

There are 4 lists in the center of the dialog.

- **WND**<br>
  Selects the scope to operate on (`\0`, `\1`, `\p[2]`...). It lists `0(h)`, `1(u)`, and `2`–`15`.
- **Surface**<br>
  Lists recognized surfaces. Selecting a surface here changes the display of the scope selected in WND to that surface.<br>
  The numbers next to Surface above the list show (the number of surfaces defined in surfaces.txt / the total including surfaces with images but no definitions).<br>
  Surfaces with only an image and no definition in `surfaces.txt` have an `*` at the end.<br>
  If the shell has a `surfacetable.txt` file (a development aid for specifying surface names and categories), the names in that file are also displayed. If `surfacetable.txt` contains `option,DisableNoDefineSurfaces`, surfaces defined in neither `surfaces.txt` nor `surfacetable.txt` are not listed. For details, see "[surfacetable.txt](https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfacetable.html)" in UKADOC.<br>
  When "Script" is on, surface aliases are also listed in the form `別名 [ALIAS->番号,…]`.
- **ID**<br>
  Shows the IDs of animations defined for the selected surface. Selecting an ID runs that animation while the surface is displayed. Entries appear in the form `ID:別名(種類)`. The types are `ONCE` `ALWY` `BIND` `TALK` `STARTTALK` `ENDTALK` `YENE` `RAND` and `PRDC`; when there are multiple types, their initials are separated by commas.<br>
  The numbers next to ID above the list show the total and the sort order (asc/desc).
- **COL**<br>
  Shows the IDs and names of collision regions defined for the selected surface. Regions defined in animations have an `A` before the ID.<br>
  The numbers next to COL above the list show the total and the sort order (asc/desc/none).

Press "▼" at the bottom left to open a menu with the following items.

- **Copy Surface List**<br>
  Copies all recognized numbered surfaces to the clipboard in the form "`surface**`", one per line.
- **ID Multi Select**<br>
  Allows you to select multiple entries in the ID list. A "GO" button appears, allowing you to run the animations for the selected IDs at once.
- **Sort by Name**<br>
  Sorts surfaces by name.
- **Reverse Sort**<br>
  Reverses the surface order.

Next to it are the total size and number of loaded image files (`〇 KB/〇 Files.`).

Further to the right are 3 checkboxes.

- **Sort**<br>
  When on, the Surface list is sorted by number (ascending). When off, it follows the order in `surfaces.txt`. It is on by default.
- **Copy**<br>
  When on, selecting a surface or animation copies a script to switch to it to the clipboard (for example, `\0\s[1]` to set `\0` to surface1, or `\0\s[1]\i[0]` when an ID is also selected).
- **Script**<br>
  When on, the selection is executed as a script (in the form `\0\s[1]\i[0]\e`). When off, the shell display is changed directly without using a script. It is on by default.

These checkbox and sort settings are saved across SSP.

### Show error log

Displays a history list of reported errors.<br>
For details, see the [Script log](scriptlog.md#エラーログ) page.

### Virtual current time change

When you set a time, SSP virtually replaces its current date and time with the specified date and time.<br>
This lets you test ghost behavior that varies by date and time without actually changing the OS clock.

![Virtual current time change](../assets/screenshots/dev/palette/timemachine.svg){ width="340" }

- **Target time**<br>
  Enter the date and time to use.
- **Current time**<br>
  The date and time within SSP, updated every second. While the time is replaced, `<<` is appended if it is shifted into the past, or `>>` if shifted into the future.
- **System time**<br>
  The actual date and time of the OS.
- **Apply**<br>
  Sets SSP's current date and time to the Target time. The clock does not stop; it continues running from that time.
- **Reset**<br>
  Stops replacing the time and restores SSP's date and time to the OS time. This button is unavailable when the time is not being replaced.

This setting affects all of SSP, not just the ghost whose developer palette is open.<br>
The replacement is saved, so it remains in effect the next time SSP starts. If this window is open when you exit, it also reopens at the next startup.<br>
If SSP starts with a replacement still in effect, a notification balloon explains how to disable it from the developer palette if you want to restore the normal time.

You can also specify a time offset at startup using the SSP startup option `--time-shift`. See [Startup options](../functions/option.md).

### SERIKO Inspector

Displays the shell definition in a tree view.<br>
Each surfaceID has separate element, collision, and animation nodes (branches), which in turn contain nodes for their respective IDs and their components, making the structure of the shell definition easy to understand at a glance.

Use the **Dump** button at the bottom right to open a save dialog and export a text file representing the structure with tab indentation (the default filename is `SERIKO.txt`).<br>
Use "[+]Expand" and "[-]Collapse" at the bottom left to open or close the entire tree.

### Reload

Reloads the item selected from the menu.<br>
Use this when you have modified, added, or deleted files during development.

- **BALLOON**<br>
  Reloads the balloon.
- **SHIORI**<br>
  Reloads SHIORI. Available only when SHIORI is loaded.
- **MAKOTO**<br>
  Reloads MAKOTO. Available only when the ghost or shell has a MAKOTO.
- **GHOST**<br>
  Reloads the ghost.
- **SHELL**<br>
  Reloads the shell.
- **ICON**<br>
  Reloads the system tray icon.

### Open/Run

Opens or runs the item selected from the menu.

- **BALLOON**<br>
  **GHOST**<br>
  **SHELL**<br>
  Opens the folders for the currently used balloon, ghost (the `ghost\master` folder), and shell, respectively.<br>
  Use these when you need to open the respective folders, which is often the case during development.
- **SHIORI LOG**<br>
  Opens the log file written by SHIORI itself. The file location is the one returned by SHIORI in the resource "[`log_path`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html#log_path)". This option is unavailable if no location is returned.<br>
  The `ssp_shiori_log.txt` recorded by SSP is created using [Enable SHIORI call log](#shiori呼出ログ有効), described above, and cannot be opened from here.
- **Git Update**<br>
  **Git Commit**<br>
  **Git Log**<br>
  **Git Revert**<br>
  **Git Export**<br>
  Use these to operate the version control tool configured under [External applications](../config/extprog.md) in Preferences. The items are labeled "Git" when the ghost folder is managed by Git, or "SVN" when it is managed by Subversion. For an unmanaged folder, they are grayed out, as in "(VCS Update)". These items do not appear if no version control tool is configured.
- **Test Update Event:Normal**<br>
  **Test Update Event:None**<br>
  **Test Update Event:Error**<br>
  **Test Update Event:Normal w/balloon**<br>
  Tests update event behavior using fictitious update content, even when there is no actual update. When you select an item, you are asked for the number of fictitious update files.<br>
  **Normal** simulates files being found and the update completing successfully.<br>
  **None** simulates no update files being found.<br>
  **Error** simulates an update being interrupted by an error (md5 mismatch).<br>
  **Normal w/balloon** simulates both the ghost and balloon updates completing successfully. Depending on [Preferences](../config/ghost.md), the balloon may be updated along with the ghost.
- **delete.txt Check**<br>
  Checks which files would be deleted according to `delete.txt` in the ghost's folder. It does not actually delete anything. The results appear in the update log.<br>
  See UKADOC's [delete.txt](https://ukatech.shillest.net/ukadoc-spec/descript_install.html#delete.txt) page for how to write `delete.txt`.
- **Update Full Check**<br>
  Tests a network update through to completion without applying the files. It downloads all update files, checks their md5 hashes, and writes the results to the update log. The ghost's files are not updated. Use this to check that an update works before publishing its files.
- **Dump Surface**<br>
  Opens a dialog for exporting surface images to files.

  - **Target character ID**<br>
    Select the character to export by number (`\0` = 0, `\1` = 1, `\p[2]` = 2, ...).
  - **Dump surface list**<br>
    Specify the surface numbers to export, using commas and hyphens. "0-10,12,15" means 0 through 10, 12, and 15. Press "Get current surface" to enter the surface currently displayed by the target character.
  - **Filename prefix**<br>
    The string added to the beginning of each output image filename. If omitted, it defaults to `surface`, producing names such as `surface0.png`.
  - **Output folder**<br>
    Select it using "Select folder". You can open the folder using "Open in Explorer".
  - **Discard image data at top-left 0,0**<br>
    This is the same setting as "zero-position cropping" in the Sakura Script `\![execute,dumpsurface]`.

  The exported content and the meanings of the options are the same as for `\![execute,dumpsurface]`. See UKADOC's [`\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト]`](https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html#bang-execute-dumpsurface-ID-prefix-ID-ID).
- **Send Shiori Request**<br>
  Opens the "Send SHIORI Request..." window, where you can send a complete request directly to SHIORI.

  - Enter a request such as `GET SHIORI/3.0`, including its headers, in the upper input field.
  - **Character encoding selection (bottom left)**<br>
    The character encoding used to send the text in the input field to SHIORI. The selected encoding is saved. If left on automatic detection, the encoding used by that SHIORI is used.
  - **Parse Response**<br>
    When on, interprets the SHIORI response and executes its `Value` as a script. When off, only sends the request and does not use the response.
  - **Send**<br>
    Sends the request.
  - **Close**<br>
    Closes the window.

  Use this to test SHIORI events with arbitrary content, independently of SSP's current state. If you exit SSP with the window open, it will also open the next time you start that ghost.
