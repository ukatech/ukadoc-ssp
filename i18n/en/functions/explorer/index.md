# Explorer

Explorer is a window that lists the ghosts, shells, balloons, headlines, plugins, languages, calendar skins, and Schedule sensors recognized by SSP, and lets you switch between them, delete them, run network updates, and more.<br>
It is useful when you have too many ghosts to choose easily from the Change ghost menu, or when you want to move items between [configured folders](../../config/folder.md).

## How to open it

- **Right-click menu → “Utilities” → “Explorer”**<br>
  The keyboard shortcut is **Ctrl - E**.<br>
  ⇒ See also the [Utilities menu](../index.md) page.
- **Sakura Script**<br>
  You can specify which type of item to display when opening it. The available commands are `\![open,ghostexplorer]` (ghosts), `\![open,shellexplorer]` (shells), `\![open,balloonexplorer]` (balloons), `\![open,headlinesensorexplorer]` (headlines), `\![open,pluginexplorer]` (plugins), `\![open,calendarskinexplorer]` (calendar skins), and `\![open,calendarpluginexplorer]` (Schedule sensors).
- **When SSP starts**<br>
  Turn on “Select a ghost at startup” under [Ghost (1)](../../config/ghost.md) in Preferences to open Explorer every time SSP starts. SSP starts with the ghost you select.<br>
  ⇒ See also [When opened at startup](#起動時に開いたとき).

There is only one Explorer window, and its size and position are saved for next time. It is associated with one of the running ghosts, and its title bar displays “Explorer - Ghost name”. If that ghost exits, Explorer is reassociated with another running ghost.<br>
The open list immediately reflects the results of actions such as switching, deleting, and network updates.

## Understanding the window

![Explorer window layout (schematic)](../../assets/screenshots/functions/explorer/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. Column headers**<br>
  From left to right, the columns are name, author, path, group, `\0` name and `\1` name (ghosts only), installation date and time, update date and time, and update result. All columns are shown by default.<br>
  **Click** a header to sort by that column. ▲ means ascending and ▼ means descending; click the same column again to reverse the order. **Double-click** a boundary between headers to fit the column width to its contents.<br>
  **Right-click** a header to choose which columns to show. The name column cannot be hidden. Column widths and visibility are saved separately for each type. Only one sort column and direction are saved, regardless of type.
- **2. Heart**<br>
  Use the heart to the left of an item's name to add it to Favorites. For details, see [Favorites](#お気に入り).
- **3. Items**<br>
  Rows shown in blue are selected items. **Click** to select an item. Ctrl-click to select multiple items, or Shift-click to select a range, but some actions are unavailable while multiple items are selected.<br>
  For types you can switch between, such as ghosts, the item currently in use is selected initially.<br>
  **Double-clicking** an item has the same effect as selecting it and pressing the button at the bottom right. Nothing happens if you hold Ctrl or Shift while doing so.<br>
  **Right-click** an item, or select it and open the “Functions” menu, to choose an action for that item. ⇒ [Right-click/Functions menu](menu.md)
- **4. “♥ only”**<br>
  Turn this on to show only Favorite items.
- **5. Filter field**<br>
  Filters the list to show only items containing the entered text. For details, see [Filtering](#絞り込み).
- **6. Buttons**<br>
  “Close” closes Explorer. The button on the right performs the main action for the selected item, and its label varies by type. For details, see [Bottom buttons](#下部のボタン).
- **7. Menus**<br>
  These are “File”, “Edit”, “Type”, “Functions”, and “Settings”. For details, see [Top menus](#上部の各メニュー).

### Icon markers

If you have configured [folders](../../config/folder.md), the icons to the left of items are colored according to their loading folder (group).<br>
![Icon colors by folder](../../assets/screenshots/functions/explorer/2.png)

Icons also have markers overlaid to indicate the following states:

- Default ghosts and balloons, and talk priority ghosts
- Items loaded through shortcuts (links)
- Ghosts for which an update was found during a network update check, and ghosts for which the check failed
- Balloons designated by a ghost for its exclusive use, and balloons designated by a ghost as its default
- Disabled plugins (their text also turns gray), and plugins whose calls are being logged

!!! tip "ヒント"

    When “Show preview images while selecting menus” under [Display](../../config/disp.md) in Preferences is \[✓\], hovering over an item in the list displays its preview image (`thumbnail.png`).<br>
    The delay before the preview appears follows the Windows setting and becomes shorter when you move between items in succession. Clicking or using the mouse wheel dismisses it.

### Date and update result columns

- **Installation date**<br>
  The date and time the item was installed.
- **Update date**<br>
  The modification date and time of the network update information file (`updates2.dau`, `updates.txt`). For folders managed by Git or Subversion, this is the date and time of the management files.
- **Update result**<br>
  The result of the last network update.

For ghosts and balloons, these values are loaded in the background. A clock icon appears in the relevant columns until loading is complete.<br>
The date columns are initially sorted with the newest items first. When sorted by name, ghosts with updates available appear first, followed by ghosts whose update checks failed.

## Filtering

Enter text in the filter field at the bottom to show only matching items. The filter takes effect shortly after you stop typing.

- Input is treated as words separated by spaces (including full-width spaces), and only items containing all the words remain.
- A word matches if it appears in the name, author name, path, `\0` name, or `\1` name. Dates and update results are not searched.
- The filter does not distinguish between uppercase and lowercase letters, full-width and half-width characters, or hiragana and katakana.
- When “♥ only” is on, only items matching both conditions remain.

To move to the filter field, press **Ctrl - F** or select “Edit→Search” from the menu. The following keys are available in the field:

- **Esc**<br>
  Clears any input and restores the full list. If the field is empty, closes Explorer.
- **Enter**<br>
  Returns focus to the list. The button at the bottom right is not pressed.

## Favorite

Mark frequently used items so you can filter them with “♥ only”. This is available for all types except shells.

- **Click** the heart to the left of an item's name, or select the item and press **Ctrl - D** (“Favorite” in the menu), to toggle its favorite status. Double-clicking the heart does not run the item.
- When multiple items are selected, all are added if at least one is not a favorite; if all are already favorites, all are removed.
- The on/off state of “♥ only” is remembered. It does not appear in the shell list.

Favorites are saved by item path in `data\profile\favorite.dat` in the SSP folder. Paths for deleted items are retained, so they become favorites again if reinstalled. Favorites are not saved when SSP is started in read-only mode (`--option readonly`).

## Type

Select “Type” from the menu to change what appears in the list.

- **Ghost**<br>
  The loaded ghosts.
- **Shell**<br>
  Only the shells of the ghost associated with Explorer are shown. This cannot be selected if no ghost is running.
- **Balloon**, **Headline**, **Plugin**<br>
  The loaded items of each type.
- **Language**<br>
  Language packs that determine SSP's display language. Changes take effect after restarting SSP.
- **Calendar skin**<br>
  Skins for the [Calendar](../calendar/index.md#カレンダースキン).
- **Schedule sensor**<br>
  Sensors that retrieve events for the [Calendar](../calendar/index.md#スケジュールセンサ).

!!! tip "ヒント"

    Select “Open shell list of this ghost” in the ghost list to view shells belonging to other ghosts. When you do this, “\[Shell/Ghost name\]” appears at the right end of the menu bar. Select it to return to the ghost list.<br>
    You can delete shells belonging to other ghosts and perform other operations on them, but you cannot switch to them.

## Menus at the top

### File

- **Reload**<br>
  Rechecks the folders where ghosts, balloons, and other items of the current type are installed, and reflects any items that have been added or removed.<br>
  Normally, you do not need to use this. Use it after moving files manually, for example.
- **Close\[Alt - F4\]**<br>
  Closes Explorer (the same as the × button at the top right).

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies information about the selected item to the clipboard. If multiple items are selected, only the first is copied.<br>
  For ghosts, the information is “ghost name, `\0` name, `\1` name, author name, distribution URL”, separated by half-width spaces. For other items, it is “item name, author name, distribution URL”.
- **Select all\[Ctrl - A\]**<br>
  Selects every item in the list.<br>
  Use this to run a network update on everything at once, for example. Depending on the number of items and the operation, processing may take some time.
- **Search\[Ctrl - F\]**<br>
  Moves to the filter field.

### Type

Changes what appears in the list. See “[Type](#種類)” in the previous section.

### Features

Operations for the selected item. This displays the same menu as right-clicking an item. It is unavailable when no item is selected.<br>
⇒ “[Right-click/Features menu](menu.md)”

### Settings

- **Disable auto close**<br>
  When on, Explorer stays open after you run a selected item, such as by switching to it. This is on by default.

## Bottom buttons

The button on the right performs the main action for the selected item, the same as the bold item in the right-click menu. Its label changes depending on the type.

- **Change\[ghost/shell/balloon/Language/Calendar skin\]**<br>
  Switches the current item to the selected one.
- **Read aloud\[headline\]**<br>
  Starts reading aloud the [headline](../../howto/headline.md) for the selected website. You may be asked to confirm whether to connect to the network.
- **Configure/Run\[plugin\]**<br>
  Opens the [plugin](../../howto/plugin.md)'s settings menu or runs it. The action depends on the plugin. For a disabled plugin, it only plays a sound.
- **Run\[Schedule sensor\]**<br>
  Retrieves scheduled events from the selected sensor.

When no ghosts are running, this button cannot be used for types other than ghosts. It also cannot be used while viewing another ghost's shells.<br>
Unless the Explorer setting is set to "Disable auto close", Explorer closes after you perform the action.

## When opened at startup

Explorer works a little differently when opened by "Select ghost at startup".

- The list shows ghosts. The ghosts that were running last time are selected by default. The bottom-right button is labeled "Run" and starts SSP with the selected ghosts. If you select more than one, all of them start.
- "Reload" and the "shell" type are unavailable. "Call ghost" is also unavailable.
- If you close Explorer with "Close" or the × button, SSP exits without starting.
