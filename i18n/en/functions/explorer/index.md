# Explorer

Explorer is a window that lists the ghosts, shells, balloons, headlines, plugins, languages, calendar skins, and Schedule sensors recognized by SSP, and lets you switch between them, delete them, run network updates, and more.<br>
It is useful when you have too many ghosts to easily choose from the change menu, or when you want to move items between [configured folders](../../config/folder.md).

## How to open it

- **Right-click menu → Features → Explorer**<br>
  The shortcut key is **Ctrl - E**.<br>
  ⇒ See also the [Features menu](../index.md) page.
- **Sakura Script**<br>
  You can specify which type to open. The available commands are `\![open,ghostexplorer]` (ghosts), `\![open,shellexplorer]` (shells), `\![open,balloonexplorer]` (balloons), `\![open,headlinesensorexplorer]` (headlines), `\![open,pluginexplorer]` (plugins), `\![open,calendarskinexplorer]` (calendar skins), and `\![open,calendarpluginexplorer]` (Schedule sensors).
- **When SSP starts**<br>
  If you turn on "Select a ghost at startup" under [Ghost (1)](../../config/ghost.md) in Preferences, Explorer opens every time SSP starts. SSP starts with the ghost you select.<br>
  ⇒ See also [When opened at startup](#起動時に開いたとき).

Only one Explorer window can be open, and its size and position are retained for next time. It is associated with one of the running ghosts, and its title bar displays "Explorer - ghost name". If that ghost closes, Explorer is reassociated with another running ghost.<br>
The results of operations such as switching, deleting, and network updates are reflected immediately in the open list.

## Understanding the window

![Diagram of the Explorer window layout](../../assets/screenshots/functions/explorer/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. Column headings**<br>
  From left to right, the columns are name, author, path, group, `\0` name and `\1` name (ghosts only), installation date and time, update date and time, and update result. All columns are shown by default.<br>
  **Click** a heading to sort by that column. ▲ indicates ascending order and ▼ indicates descending order; click the same column again to reverse the order. **Double-click** a heading boundary to fit the column width to its contents.<br>
  **Right-click** a heading to choose which columns to show. The name column cannot be hidden. Column widths and visibility are remembered separately for each type. Only one sort column and direction are remembered, regardless of type.
- **2. Heart**<br>
  Use the heart to the left of an item's name to add it to Favorites. For details, see [Favorites](#お気に入り).
- **3. Items**<br>
  Rows shown in blue are selected items. **Click** an item to select it. Ctrl-click to select multiple items, or Shift-click to select a range, though some operations are unavailable while multiple items are selected.<br>
  For types you can switch between, such as ghosts, the item currently in use is selected initially.<br>
  **Double-clicking** an item has the same effect as selecting it and pressing the button at the bottom right. Nothing happens if you hold Ctrl or Shift while doing so.<br>
  **Right-click** an item or open the Features menu while it is selected to choose an operation for that item. ⇒ [Right-click/Features menu](menu.md)
- **4. "♥ only"**<br>
  Turn this on to show only Favorite items.
- **5. Filter field**<br>
  Shows only items containing the entered text. For details, see [Filtering](#絞り込み).
- **6. Buttons**<br>
  "Close" closes Explorer. The button on the right performs the main operation on the selected item, and its label varies by type. For details, see [Bottom buttons](#下部のボタン).
- **7. Menus**<br>
  These are "File", "Edit", "Type", "Features", and "Settings". For details, see [Top menus](#上部の各メニュー).

### Icon markers

If you have configured [folder settings](../../config/folder.md), the icons to the left of items are colored according to their loading folder (group).<br>
![Icon colors by folder](../../assets/screenshots/functions/explorer/2.png)

Icons can have markers overlaid to indicate the following states:

- The default ghost and balloon, and the talk priority ghost
- Items loaded through a shortcut (link)
- Ghosts for which an update was found during a network update check, and ghosts for which the check failed
- Balloons designated by a ghost for its exclusive use, and balloons designated by a ghost as its default
- Disabled plugins (whose text is also gray), and plugins with call logging enabled

!!! tip "ヒント"

    When "Show preview images while selecting from menus" under [Display](../../config/disp.md) in Preferences is set to \[✓\], hovering over an item in the list displays its preview image (`thumbnail.png`).<br>
    The delay before the image appears follows Windows settings and is shorter when moving between items in succession. Clicking or using the mouse wheel dismisses it.

### Date and update result columns

- **Installation date**<br>
  The date and time the item was installed.
- **Update date**<br>
  The date and time the network update information files (`updates2.dau`, `updates.txt`) were updated. For folders managed by Git or Subversion, this is the date and time of the management files.
- **Update result**<br>
  The result of the last network update.

For ghosts and balloons, these values are loaded in the background. A clock icon appears in the relevant columns until loading is complete.<br>
By default, the date columns are sorted with the newest items first. When sorted by name, ghosts with updates found appear first, followed by ghosts whose update checks failed.

## Filtering

Enter text in the filter field at the bottom to show only matching items. The filter takes effect shortly after you stop typing.

- Input is treated as words separated by spaces (including full-width spaces), and only items containing all words remain.
- A word matches if it appears in the name, author name, path, `\0` name, or `\1` name. Dates and update results are not searched.
- The filter does not distinguish between uppercase and lowercase letters, full-width and half-width characters, or hiragana and katakana.
- When "♥ only" is on, only items matching both conditions remain.

Press **Ctrl - F** or select "Edit→Search" from the menu to move to the filter field. You can use the following keys in the field:

- **Esc**<br>
  Clears any input and restores the full list. If the field is empty, closes Explorer.
- **Enter**<br>
  Returns focus to the list. This does not press the button at the bottom right.

## Favorite

Mark frequently used items so you can filter them with "♥ only". This is available for all item types except shells.

- **Click** the heart to the left of an item's name, or select the item and press **Ctrl - D** ("Favorite" in the menu) to toggle its favorite status. Double-clicking the heart does not run the item.
- When multiple items are selected, all are added if any are not favorites; if all are already favorites, all are removed.
- The on or off state of "♥ only" is remembered. It does not appear in the shell list.

Favorites are stored by item path in `data\profile\favorite.dat` in the SSP folder. Paths for deleted items are retained, so reinstalling an item makes it a favorite again. Favorites are not saved when SSP is started in read-only mode (`--option readonly`).

## Type

Use "Type" in the menu to change what appears in the list.

- **Ghost**<br>
  The loaded ghosts.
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

    Select "Open shell list of this ghost" in the ghost list to see shells belonging to other ghosts. In this view, "\[Shell/Ghost name\]" appears at the right end of the menu bar. Select it to return to the ghost list.<br>
    You can delete shells belonging to other ghosts, but you cannot switch to them.

## Menu bar

### File

- **Reload**<br>
  Rescans the folders where ghosts, balloons, and other items of the currently displayed type are installed, reflecting any additions or removals.<br>
  This is usually unnecessary. Use it after moving files manually, for example.
- **Close\[Alt - F4\]**<br>
  Closes Explorer (the same as the × button at the top right).

### Edit

- **Copy\[Ctrl - C\]**<br>
  Copies information about the selected item to the clipboard. If multiple items are selected, only the first is copied.<br>
  For ghosts, the information is "ghost name, `\0` name, `\1` name, author name, distribution URL", separated by half-width spaces. For other items, it is "item name, author name, distribution URL".
- **Select all\[Ctrl - A\]**<br>
  Selects all items in the list.<br>
  Use this, for example, to perform a network update on all items at once. Processing may take time depending on the number of items and the operation.
- **Search\[Ctrl - F\]**<br>
  Moves to the filter field.

### Type

Changes what appears in the list. See "[Type](#種類)" in the previous section.

### Features

Operations for the selected item. This displays the same menu as right-clicking an item. It is unavailable when no item is selected.<br>
⇒ "[Right-click/Features menu](menu.md)"

### Settings

- **Disable auto close**<br>
  When on, Explorer stays open after you run a selected item (such as by switching to it). This is on by default.

## Buttons at the bottom

The button on the right performs the main action for the selected item, matching the bold item in the right-click menu. Its label changes depending on the type.

- **Change\[ghost/shell/balloon/Language/Calendar skin\]**<br>
  Changes the current item to the selected one.
- **Read aloud\[headline\]**<br>
  Starts reading aloud the [headline](../../howto/headline.md) for the selected website. You may be asked to confirm whether to connect to the network.
- **Configure/Run\[plugin\]**<br>
  Opens the [plugin](../../howto/plugin.md)'s settings menu or runs it. The action depends on the plugin. For a disabled plugin, it only plays a sound.
- **Run\[Schedule sensor\]**<br>
  Retrieves scheduled events from the selected sensor.

When no ghosts are running, this button cannot be used for types other than ghosts. It also cannot be used while viewing another ghost's shells.<br>
Unless Explorer is set to "Disable auto close", it closes after the action is performed.

## When opened at startup

Explorer works a little differently when opened through "Select ghost at startup".

- The list contains ghosts. The ghosts that were running last time are selected by default. The button at the bottom right is "Run", and starts SSP with the selected ghosts. If you select multiple ghosts, they all start.
- "Reload" and the "shell" type are unavailable. "Call ghost" is also unavailable.
- If you close Explorer using "Close" or the × button, SSP exits without starting.
