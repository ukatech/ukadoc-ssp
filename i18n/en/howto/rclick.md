# Basic usage: Right-click menu

**Right-click** a character to open the right-click menu (owner-drawn menu).<br>
Most SSP operations are performed through this menu.

If a character moves off-screen, **right-click** the SSP icon in the notification area (task tray) at the bottom right of the screen. This opens the same menu as right-clicking the main character.

The right-click menu generally has different contents for the main character (Emily in Emily/Phase4.5) and subcharacters (Teddy and Emilio in Emily/Phase4.5). The subcharacter menu is shorter and contains only some of the items.<br>
Items marked <strong>【Sub】</strong> on this page also appear in the subcharacter menu.

!!! tip "ヒント"

    ![Emily/Phase4.5 menu](../assets/screenshots/howto/rclick/1.png)<br>
    *Menu item names may vary depending on the ghost* (the image shows the Emily/Phase4.5 menu).<br>
    If you find this confusing, you can turn off ghost-defined menu labels under [Ghost (1)](../config/ghost.md) in Preferences.

## Menu layout

![Right-click menu diagram](../assets/screenshots/howto/rclick/menu.svg)

The menu is arranged by function, as shown in the diagram. The diagram is a simplified example; the actual menu may have more or fewer items, or some items may be unavailable, depending on the ghost and its state.

1. [Ghost-related items](#ゴーストに関する項目): Recommendations, Portal sites, network update, Uninstall
2. [Headlines, plugins, and mail](#ヘッドラインプラグインメール): RSS/Headlines, Plugins, Check mail
3. [Size controls](#大きさを変える項目): Shell scale, Balloon scale
4. [Utilities and Options](#機能と設定): Utilities, Options
5. [Ghost, shell, and balloon controls](#ゴーストシェルバルーンを切り替える項目): Change ghost, Call another ghost, Shell, Dressup, Balloon, Recently used
6. [Information, language, and minimize](#情報言語アイコン化): Information, Language, Minimize
7. [Close and Close all](#終了と全て終了): Close, Close all

## Ghost-related items

- **Recommendations** **【Sub】**<br>
  A collection of links to sites, ghost download pages, and other resources recommended by the ghost or its author.<br>
  Select a link to open the site in your browser. You can change the browser under [External apps](../config/extprog.md) in Preferences.
- **Portal sites**<br>
  ![Emily/Phase4.5 recommendations menu](../assets/screenshots/howto/rclick/2.png)<br>
  A collection of links to sites associated with the ghost or shell authors, portal sites, and other resources.<br>
  Select a link to open the site in your browser. You can change the browser under [External apps](../config/extprog.md) in Preferences.
- **Network update**<br>
  Updates the ghost over the internet to the latest version.<br>
  This option is unavailable for ghosts that do not support it.
- **Uninstall**<br>
  Uninstalls the current ghost.<br>
  A confirmation screen appears when you select this, so don't worry if you click it by mistake.<br>
  ![Uninstall confirmation screen](../assets/screenshots/howto/rclick/5.png)<br>
  Some ghosts do not allow you to select this item. To make it always available, turn on “Always show uninstall menu” under [General](../config/ippan.md) in Preferences.

## Headlines, plugins, and mail

- **RSS/Headlines**<br>
  Select an installed headline sensor to retrieve website updates.<br>
  ⇒ [RSS/Headlines](headline.md)
- **Plugins**<br>
  Launches an installed plugin. Each plugin provides different features.<br>
  ⇒ [Plugins](plugin.md)
- **Check mail**<br>
  Checks your mail according to the [POP](../config/pop.md) settings in Preferences.<br>
  You can change the mail application under [External apps](../config/extprog.md) in Preferences.

## Size controls

- **Shell scale**<br>
  ![Shell scale submenu](../assets/screenshots/howto/rclick/4.png){ width="353" }<br>
  Enlarges or reduces the character image (shell).
- **Balloon scale**<br>
  Enlarges or reduces the balloon (speech bubble).<br>
  If the balloon is set to follow the shell scale (“Link balloon scale too” in Ghost preferences), its size changes with the shell scale.<br>
  ⇒ [Options: Ghost preferences](../config/eachghost.md)

## Utilities and Options

- **Utilities**<br>
  Opens various features included with SSP, such as Calendar, SSP messenger, and Explorer.<br>
  ⇒ [Utilities menu](../functions/index.md)
- **Options**<br>
  Contains dialogs for configuring SSP and ghosts, as well as items for changing some settings directly.<br>
  ⇒ [Options menu](../config/index.md)

## Ghost, shell, and balloon controls

- **Change ghost**<br>
  Changes the current ghost to another one.<br>
  If you select the current ghost, it will be reloaded.
- **Call another ghost**<br>
  Displays another ghost while keeping the current one open. Use this to have multiple ghosts on screen at the same time.
- **Shell**<br>
  Changes the shell used by the current ghost to another installed shell.
- **Dressup** **【Sub】**<br>
  Available when the shell supports Dressup. Changes the character's available dressup options.
- **Balloon**<br>
  Changes the balloon (speech bubble) used by the current ghost.
- **Recently used**<br>
  ![Recently used submenu](../assets/screenshots/howto/rclick/3.png)<br>
  Shows your usage history for ghosts, balloons, headlines, and plugins.<br>
  You can use this menu to run recently used items again.

## Information, language, and minimize

- **Information**<br>
  Displays information about SSP, the current ghost, and more. You can also open the current ghost's readme here.<br>
  ⇒ [Information menu](../about/information.md)
- **Language**<br>
  Changes the language of the SSP interface. The change takes effect after you restart SSP.<br>
  This does not translate the ghost's dialogue.
- **Minimize** (Ctrl+I)<br>
  Minimizes the ghost. To restore it, **double-click** the icon in the notification area (task tray).

## Close and Close all

- **Close** **【Sub】** (Ctrl+W)<br>
  If multiple ghosts are running, closes only the ghost whose menu you opened.<br>
  If you close the last ghost, SSP also exits.
- **Close all** **【Sub】** (Ctrl+Q)<br>
  Closes all ghosts and exits SSP.<br>
  If SSP is configured to restore ghosts from the previous session, all ghosts will start the next time you launch SSP. You can change startup settings under [Ghost (1)](../config/ghost.md) in Preferences.

Shortcut keys are listed in [Shortcut list](../functions/shortcut.md).
