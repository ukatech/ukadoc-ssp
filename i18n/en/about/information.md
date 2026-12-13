# Information menu

The submenu opened from "Information" in the right-click menu is called the Information menu.<br>
It brings together items for finding information, such as the SSP version and help, the current ghost's readme and terms of use, and a usage statistics graph.

![Diagram of the Information submenu](../assets/screenshots/about/information/menu.svg){ width="250" }

The Information menu is only available in the [right-click menu](../howto/rclick.md) on the Sakura side (main character). It does not appear in the Unyu side's (sub-character's) menu.<br>
If the shell is off-screen, you can also open the same menu by **right-clicking** the ghost's icon in the task tray.

## List of items

Items are listed in menu order.

| Item | Description |
|---|---|
| [About SSP](#sspについて) | Displays the SSP version and operating environment. |
| [About this ghost](#キャラクタについて) | Displays the readmes for the ghost, shell, and balloon. |
| [Terms of this ghost](#キャラクタの利用条件) | Displays the ghost's terms of use. |
| [Help](#説明書) | Opens SSP's help. |
| [AI graph](#aiグラフ) | Displays the ghost's internal state as a radar chart. |
| [Ghost usage statistics](#使用頻度表示) | Displays ghost usage time and launch counts. |
| [Output system information](#システム情報を書出) | Exports information about the operating environment to a text file. |

## Item names and availability

### Item names changed by ghosts

The names of Information menu items may differ depending on the ghost (their positions remain the same).<br>
A ghost can change item names using SHIORI resources (such as `readmebutton.caption`; `inforootbutton.caption` controls the name of the whole menu) or make items unavailable.

If you find this confusing, turn on "Do not use ghost-defined menus" under "[Ghost (1)](../config/ghost.md)" in Preferences. This ignores the ghost's settings and displays the menu with its standard item names and availability.

### When items are unavailable

Information menu items can be selected regardless of the ghost's state (temporary launch, minimized, or restricted mode).<br>
However, the following items may be unavailable or may open nothing when selected, depending on the circumstances.

- **Terms of this ghost**<br>
  This item is grayed out and unavailable if there is no terms of use file in the ghost's folder.
- **About this ghost**<br>
  If none of the ghost, shell, or balloon has a readme, selecting this item opens nothing.

## Item details

### About SSP

Displays information such as the SSP version, operating environment, and development environment, along with the readme.txt embedded in `ssp.exe`, in a text-only window. SSP's URL appears at the bottom left of the window.<br>
This may be useful when you need to copy and paste information into a bug report.

### About this ghost

![Emily/phase4.5 readme.txt](../assets/screenshots/about/information/2.png)<br>
Opens the current ghost's readme.<br>
You can also switch using the controls at the bottom left to display the current shell's or balloon's readme.

- No tab is created for any component whose readme cannot be found.
- In each folder, SSP looks for the file specified by `readme` in `descript.txt`. If none is found, it looks for files named `readme.md`, `readme.rtf`, `readme.txt`, `お読みください.txt`, and so on.
- Supported formats are Markdown, RTF, and text files. HTML cannot be displayed.

### Terms of this ghost

Displays the current ghost's terms of use.<br>
It looks for files with the following names in the ghost's folder. If more than one exists, files higher in the list take priority.

1. `terms.md`
2. `terms.markdown`
3. `terms.rtf`
4. `terms.txt`

- The display format is determined by the file extension. Images in Markdown are resolved relative to the ghost's folder.
- For ghosts without a terms of use file, this item is grayed out and unavailable.

### Help

Opens SSP's help (the page you are reading now).

### AI graph

![Traffic☆Train AI graph](../assets/screenshots/about/information/3.png)<br>
Displays information set by each ghost as a radar chart (the image shows an example from Traffic☆Train).<br>
Nothing is displayed if no information is set.

- The displayed values are returned by the ghost through SHIORI resources (`getaistate` and `getaistateex`). In addition to values, the ghost can return axis names, additive values to highlight, and maximum values.
- Ghosts using `getaistateex` can display multiple graphs.
- If the window is already open, it is brought to the front instead of opening a new one.

### Ghost usage statistics

![Usage statistics](../assets/screenshots/about/information/4.png)<br>
Opens the usage statistics graph.<br>
It displays a list of past ghost usage times and launch counts, along with a pie chart showing usage proportions.<br>
You can also check the number of installed ghosts and the number you have launched.<br>
If the history spans multiple pages, use the buttons at the top right to turn the pages.<br>
You can also save a screenshot of the usage statistics graph in PNG or WebP (lossless) format using the button next to the × at the top left.

### Output system information

Exports information about the running system to a text file.<br>
Selecting this item opens a dialog where you can choose where to save the file. The default file name is `SYSTEMINFO.txt`.<br>
It may be helpful to include this file with a bug report.

- The exported information includes the SSP version, OS, UAC status, current time, memory, CPU, drives, monitors, environment variables, lists of running processes and modules, and SSP settings.
- Among the SSP settings, the user name, preferred name, birthday, gender, and proxy user name and password are not exported.
- Environment variables and folder names may contain personal information. Check the contents before sharing the file with others.
