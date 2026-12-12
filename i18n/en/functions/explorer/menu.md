# Explorer: Right-click / Functions menu

This page describes the menu that appears when you right-click an item in Explorer or open the “Functions” menu with an item selected.<br>
The menu contents vary depending on the type of list (ghosts, shells, balloons, etc.).

The **default** menu item is shown in bold. It performs the same action as double-clicking the item or clicking the button at the bottom right of Explorer.<br>
Items that are not applicable in the current state are grayed out and cannot be selected. The **Ctrl - ○** shortcuts shown in the menu can be used when the list has focus.

!!! tip "ヒント"

    When you select 6 or more items and perform an operation such as deleting them or opening their folders, a confirmation prompt appears.

## Common items

- **Delete**<br>
  Uninstalls the selected items. The files are moved to the Recycle Bin.<br>
  Items currently in use cannot be deleted. These include running ghosts, the active balloon, language and Calendar skin, and enabled plugins. In addition to shells in use, shells inside `master` and the last remaining shell cannot be deleted.<br>
  A confirmation prompt appears if you try to delete a balloon designated by a ghost as its exclusive or default balloon. Also, if deleting a ghost leaves a balloon with no ghosts designating it as exclusive, you will be asked whether to delete that balloon too.
- **Open folder\[Ctrl - O\]**<br>
  Opens the folder containing the selected item's files. The program used is determined by the file manager setting in Preferences under “[External programs](../../config/extprog.md)”.
- **Move to folder (group)\[Ghosts, balloons, headlines and plugins\]**<br>
  Moves the selected items to another [loading folder (group)](../../config/folder.md). The submenu lists the folder names. If an item with the same name exists at the destination, the moved item is renamed.<br>
  Running ghosts, the active balloon and enabled plugins cannot be moved. This item is also unavailable if there is only one loading folder.
- **Open source URL\[Ctrl - J\]**<br>
  Opens the item's distribution site in a browser. This is unavailable for items without source information.
- **Open README**<br>
  Displays the item's README. This is unavailable for items without a README.
- **Network update\[Ctrl - U\]**<br>
  Runs a network update. A window shows the update progress and closes automatically when finished.<br>
  Ghosts are updated without being started. This is unavailable if any selected ghost is running. For items other than ghosts, only those with an update URL are eligible.
- **Create update files**, **Create NAR**, **Create update files and NAR**, **Create zip+txt update package**<br>
  These features are for people distributing ghosts and other items. They create distribution files from the selected item's folder.<br>
  “Create update files” creates `updates2.dau` and `updates.txt` for network updates (which files are created is determined in Preferences under “[Development/Other](../../config/dev.md)”). For ghosts, identical files are created both directly under the ghost's folder and under `ghost\master` for compatibility.<br>
  “Create NAR” packages the item into a single NAR file (the destination is determined by “NAR creation location” in Preferences under “Development/Other”). “Create update files and NAR” performs both operations at once. “Create zip+txt update package” creates a zip file and an update file in `updates.txt` format.
- **Favorite\[Ctrl - D\]\[Except shells and headlines\]**<br>
  Toggles whether the selected items are registered as Favorites. If all selected items are already registered, a check mark appears and selecting this item removes them from Favorites.<br>
  ⇒ “[Favorite](index.md#お気に入り)”

## Ghost items

- **Change\[Ctrl - H\] (Default)**<br>
  Changes the current ghost to the selected one.
- **Call ghost\[Ctrl - G\]**<br>
  Starts another ghost while keeping the current ghost running. If multiple ghosts are selected, all of them are called. This is unavailable in Explorer when it was opened at startup.
- **Create startup shortcut**<br>
  Creates a desktop shortcut that starts SSP with the selected ghost. The shortcut is named after the ghost. If multiple ghosts are selected, a shortcut named `MultiGhostBoot` is created to start all of them.
- **Start this ghost automatically when the OS starts**<br>
  Creates a shortcut (`SSP-Startup`) in the Windows Startup folder that starts SSP with the selected ghost.
- **Open shell list of this ghost**<br>
  Displays the selected ghost's shell list. Use this to view another ghost's shells.<br>
  ⇒ “[Types](index.md#種類)”
- **Set as default ghost**<br>
  Sets the selected ghost as the one to start by default, such as when restarting after an error.<br>
  The 【![Default mark](../../assets/screenshots/functions/explorer/menu/5.png)】 mark is overlaid on the selected ghost's icon.
- **Set as talk priority ghost**<br>
  Sets the selected ghost as the one given priority to speak for SSTP and similar requests that do not specify a ghost.<br>
  The 【![Talk priority mark](../../assets/screenshots/functions/explorer/menu/6.png)】 mark is overlaid on the selected ghost's icon. If the default ghost and talk priority ghost are the same, the mark appears as 【![Both default and talk priority](../../assets/screenshots/functions/explorer/menu/7.png)】.
- **Network update (Check only)**<br>
  Checks whether a network update is needed without performing the update. The icons of ghosts with available updates and ghosts whose checks failed are marked.
- **Smart update with RSS**<br>
  Retrieves SSP update information (RSS), automatically selects ghosts with available updates, and updates them together. All ghosts are included regardless of the current selection.
- **Check for updates using RSS (Check only)**<br>
  Uses the same update information as above to check for updates without installing them.
- **Clear update check flag**<br>
  Clears all icon marks added by “Check only”.
- **Register with Ghost Captor Sakura**<br>
  Sends the selected ghosts' names and network update URLs to Ghost Captor Sakura for registration. Ghosts that are already registered are not sent. The results appear in a list in the window for each ghost. Ghosts without a network update URL cannot be registered.

## Shell items

- **Change\[Ctrl - H\] (Default)**<br>
  Changes the current shell to the selected one. This is unavailable when viewing another ghost's shell list.

The other items—“Delete”, “Open folder”, “Open source URL”, “Open README”, “Network update” and the items for creating distribution files—are described under [Common items](#共通する項目). The shell list does not have Move to folder (group) or Favorite.

## Balloon items

- **Change\[Ctrl - H\] (Default)**<br>
  Changes the current balloon to the selected one.
- **Set as default balloon**<br>
  Sets the selected balloon as the default to use when a ghost does not specify a balloon, including when its specified balloon is unavailable.<br>
  The 【![Default mark](../../assets/screenshots/functions/explorer/menu/5.png)】 mark is overlaid on the selected balloon's icon.

## Headline items

- **Read aloud\[Ctrl - H\] (Default)**<br>
  Starts headline sensing and reads the headline aloud. You may be asked to confirm whether to connect to the network.
- **Show web page\[Ctrl - W\]**<br>
  Opens the site distributing the RSS feed or headline in a browser.

“Delete”, “Open folder” and “Move to folder (group)” are described under [Common items](#共通する項目).

## Plugin items

- **Configure/Run\[Ctrl - H\] (Default)**<br>
  Opens the plugin's settings or runs it. The actual behavior varies by plugin. For a disabled plugin, only a sound is played.
- **Enable/Disable**<br>
  Toggles the plugin between enabled and disabled. A disabled plugin is recognized but not loaded. Its text in the list is grayed out.
- **Call log**<br>
  **【開発】** Toggles whether to record a call log for the selected plugin. This applies only to enabled plugins and is available only when “Enable developer features” is on in Preferences under “[General](../../config/ippan.md)”.

## Language, Calendar skin and Schedule sensor items

- **Change\[Ctrl - H\] (Default)\[Language, Calendar skin\]**<br>
  Changes to the selected language or Calendar skin. Language changes take effect after restarting SSP.
- **Run\[Ctrl - H\] (Default)\[Schedule sensor\]**<br>
  Retrieves schedule entries from the selected sensor. You may be asked to confirm whether to connect to the network.

The other items are described under [Common items](#共通する項目).
