# Explorer

Explorer lists the ghosts, shells, balloons, headlines, plugins, languages, calendar skins, and Schedule sensors recognized by SSP, and lets you switch, delete, or perform network updates on them.<br>
You can use it when you have too many ghosts to easily choose from the change menu, or when you want to move items between [configured folders](../../config/folder.md).

## How to open it

- **Right-click menu → "Functions" → "Explorer"**<br>
  The shortcut key is **Ctrl - E**.<br>
  ⇒ See also the [Functions](../index.md) page.
- **Sakura Script**<br>
  You can open Explorer to a specific type: `\![open,ghostexplorer]` (ghosts), `\![open,shellexplorer]` (shells), `\![open,balloonexplorer]` (balloons), `\![open,headlinesensorexplorer]` (headlines), `\![open,pluginexplorer]` (plugins), `\![open,calendarskinexplorer]` (calendar skins), or `\![open,calendarpluginexplorer]` (Schedule sensors).
- **When SSP starts**<br>
  Turn on "Select a ghost at startup" under Preferences → "[Ghost (1)](../../config/ghost.md)" to open Explorer every time SSP starts. SSP starts with the ghost you select.<br>
  ⇒ See also [When opened at startup](#起動時に開いたとき).

Only one Explorer window can be open, and its size and position are saved for next time. It is associated with one of the running ghosts, and its title bar reads "Explorer - Ghost name". When that ghost exits, Explorer is associated with another running ghost.<br>
The open list is updated immediately to reflect changes such as switching, deletion, and network updates.

## Understanding the window

![Explorer window layout (schematic)](../../assets/screenshots/functions/explorer/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. Column headers**<br>
  From left to right, the columns are name, author, path, group, `\0` name and `\1` name (ghosts only), installation date and time, update date and time, and update result. All columns are shown by default.<br>
  **Click** a header to sort by that column. ▲ indicates ascending order and ▼ indicates descending order; click the same column again to reverse the order. **Double-click** the boundary between headers to fit the column width to its contents.<br>
  **Right-click** a header to choose which columns to show. The name column cannot be hidden. Column widths and visibility are saved separately for each type. Only one sort column and direction are saved for all types.
- **2. Heart**<br>
  Use the heart to the left of an item's name to add it to Favorites. For details, see [Favorites](#お気に入り).
- **3. Items**<br>
  The rows shown in blue are selected items. **Click** an item to select it. Hold Ctrl while clicking to select multiple items, or Shift to select a range, but some operations are unavailable while multiple items are selected.<br>
  For types you can switch between, such as ghosts, the item currently in use is selected initially.<br>
  **Double-clicking** an item is equivalent to selecting it and pressing the button at the bottom right. Nothing happens if Ctrl or Shift is held down.<br>
  **Right-click** an item, or open the "Functions" menu while it is selected, to choose an operation for it. ⇒ [Right-click/Functions menu](menu.md)
- **4. "♥ only"**<br>
  Turn this on to show only Favorite items.
- **5. Filter field**<br>
  Shows only items containing the entered text. For details, see [Filtering](#絞り込み).
- **6. Buttons**<br>
  "Close" closes Explorer. The button on the right performs the main operation for the selected item; its label varies by type. For details, see [Bottom buttons](#下部のボタン).
- **7. Menus**<br>
  The menus are "File", "Edit", "Type", "Functions", and "Settings". For details, see [Top menus](#上部の各メニュー).

### Icon markers

If you have configured [folder settings](../../config/folder.md), the icons to the left of items are colored according to their loading folder (group).<br>
![Icon colors by folder](../../assets/screenshots/functions/explorer/2.png)

Icons are overlaid with markers indicating the following states:

- The default ghost and balloon, and the talk priority ghost
- Items loaded through a shortcut (link)
- Ghosts for which a network update check found an update, and ghosts for which the check failed
- Balloons designated by the ghost for its exclusive use, and balloons designated by the ghost as its default
- Disabled plugins (their text is also gray) and plugins for which call logging is enabled

!!! tip "ヒント"

    When "Show preview images while selecting menus" under Preferences → "[Display](../../config/disp.md)" is \[✓\], hovering over an item in the list displays its preview image (`thumbnail.png`).<br>
    The delay before it appears follows the Windows settings and is shorter when you move between items in succession. Clicking or using the mouse wheel dismisses it.

### Date, time, and update result columns

- **Installation date and time**<br>
  The date and time the item was installed.
- **Update date and time**<br>
  The last modified date and time of the network update information file (`updates2.dau` or `updates.txt`). For folders managed with Git or Subversion, this is the date and time of the version control metadata.
- **Update result**<br>
  The result of the last network update.

For ghosts and balloons, these values are loaded in the background. A clock icon appears in the relevant columns until loading is complete.<br>
By default, date and time columns are sorted with the newest items first. When sorted by name, ghosts with updates available appear first, followed by ghosts whose update checks failed.

## Filtering

Enter text in the filter field at the bottom to show only matching items. The filter takes effect shortly after you stop typing.

- Input is treated as words separated by spaces (including full-width spaces), and only items containing all the words remain.
- A word matches if it appears in the name, author name, path, `\0` name, or `\1` name. Dates, times, and update results are not searched.
- The filter does not distinguish between uppercase and lowercase letters, full-width and half-width characters, or hiragana and katakana.
- When "♥ only" is on, only items matching both conditions remain.

Press **Ctrl - F** or select "Edit→Search" from the menu to move to the filter field. You can use the following keys in the field:

- **Esc**<br>
  Clears any input and restores the full list. If the field is empty, closes Explorer.
- **Enter**<br>
  Returns focus to the list. The button in the lower-right corner is not pressed.

## Favorite

Mark frequently used items so you can filter them with "♥ only". This is available for all types except shells.

- **Click** the heart to the left of an item's name, or select the item and press **Ctrl - D** ("Favorite" in the menu) to toggle its favorite status. Double-clicking the heart does not launch the item.
- When multiple items are selected, all are added if at least one is not already a favorite. If all are favorites, all are removed.
- The on/off state of "♥ only" is remembered. It does not appear in the shell list.

Favorites are saved by item path in `data\profile\favorite.dat` in the SSP folder. Paths of deleted items remain, so they become favorites again if reinstalled. Favorites are not saved when SSP is started in read-only mode (`--option readonly`).

## Types

Use "Type" in the menu to change what appears in the list.

- **Ghost**<br>
  Loaded ghosts.
- **Shell**<br>
  Only shells belonging to the ghost associated with Explorer are shown. This cannot be selected if no ghost is running.
- **Balloon**, **Headline**, **Plugin**<br>
  The loaded items of each type.
- **Language**<br>
  Language packs that determine SSP's display language. Changes take effect after restarting SSP.
- **Calendar skin**<br>
  Skins for the [Calendar](../calendar/index.md#カレンダースキン).
- **Schedule sensor**<br>
  Sensors that retrieve events for the [Calendar](../calendar/index.md#スケジュールセンサ).

!!! tip "ヒント"

    Select "Open shell list of this ghost" in the ghost list to see shells belonging to other ghosts. The right end of the menu bar will show "\[Shell/Ghost name\]". Select it to return to the ghost list.<br>
    You can delete shells belonging to other ghosts, but you cannot switch to them.

## Menus at the top

### File

- **Reload**<br>
  Rechecks the folders where ghosts, balloons, and other items of the current type are installed, reflecting any additions or removals.<br>
  You normally do not need to use this. Use it after manually moving files, for example.
- **Close\[Alt - F4\]**<br>
  Closes Explorer (the same as the × button in the upper-right corner).

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies information about the selected item to the clipboard. If multiple items are selected, only the first is copied.<br>
  For ghosts, the fields are "ghost name, `\0` name, `\1` name, author name, distribution URL", separated by half-width spaces. For other items, they are "item name, author name, distribution URL".
- **Select all\[Ctrl - A\]**<br>
  Selects all items in the list.<br>
  Use this to perform a network update on all items at once, for example. Processing may take time depending on the number of items and the operation.
- **Search\[Ctrl - F\]**<br>
  Moves to the filter field.

### Type

Changes what appears in the list. See "[Types](#種類)" in the previous section.

### Functions

Operations for the selected item. This is the same menu that appears when you right-click an item. It is unavailable when no item is selected.<br>
⇒ "[Right-click/Functions menu](menu.md)"

### Settings

- **Disable auto close**<br>
  When on, Explorer stays open after you launch a selected item (by switching to it, for example). This is on by default.

## Bottom buttons

The button on the right performs the main action for the selected item, matching the bold item in the right-click menu. Its label changes depending on the type.

- **Change\[ghost/shell/balloon/Language/Calendar skin\]**<br>
  Switches from the current item to the selected one.
- **Read aloud\[headline\]**<br>
  Starts reading the selected website's [headline](../../howto/headline.md) aloud. You may be asked to confirm whether to connect to the network.
- **Configure/Run\[plugin\]**<br>
  Opens the [plugin](../../howto/plugin.md)'s settings menu or runs it. The action depends on the plugin. For disabled plugins, it only plays a sound.
- **Run\[Schedule sensor\]**<br>
  Retrieves events from the selected sensor.

When no ghosts are running, this button is unavailable for types other than ghosts. It is also unavailable while viewing another ghost's shells.<br>
Unless Explorer is set to "Disable auto close", it closes after the action is performed.

## When opened at startup

Explorer works a little differently when opened by "Select a ghost at startup".

- The list contains ghosts. The ghosts that were running last time are selected by default. The bottom-right button is "Run", and SSP starts with the selected ghost. If you select multiple ghosts, they all start.
- "Reload" and the "shell" type are unavailable. "Call ghost" is also unavailable.
- If you close Explorer with "Close" or the × button, SSP exits without starting.
