# Preferences: Display

This page explains the Display page of the Preferences dialog, which you can open from the Options submenu of the right-click menu.

Use this page to configure display settings.

## Settings

- **Do not change the cursor (takes effect when the next ghost is loaded)**<br>
  When ON, the cursor will not change, even when a balloon includes a mouse cursor.<br>
  Turn this ON if you do not want balloons to change the mouse cursor.
- **Desktop bottom offset (0 is normally fine)**<br>
  Specifies how many pixels to offset the character from the bottom of the desktop.<br>
  For example, you can use this to prevent the character from being hidden behind the taskbar when the taskbar is set to auto-hide.
- **Fit menu width to background image**<br>
  Normally, the menu width is determined by its items, but this setting matches it to the width of the menu image provided by the ghost.<br>
  This makes the entire ghost menu image visible.
- **Show preview images when selecting menu items**<br>
  Shows a preview image (thumbnail.png), if available, when selecting items in right-click menus such as those for changing or calling ghosts, or changing shells or balloons.<br>
  In the \[—\] state, previews appear only in menus; in the \[✓\] state, they also appear when you hover the mouse over an item in Explorer.
- **Vertical menu padding (default: 2)**<br>
  Sets the padding for each row in the right-click menu.<br>
  A value of 2 matches Windows menu spacing, but you can change it as needed to improve readability.
- **Group some menus into submenus**<br>
  If you have configured multiple folders in [Preferences: Folders](folder.md), turning this ON separates menus by folder.<br>
  This applies to all menus for which folders can be configured, including ghosts and balloons.<br>
  This is useful if you have many ghosts installed and want to display them in an organized way.
- **Maximum characters in ghost and balloon menus (5-255)**<br>
  This helps prevent menus from filling the screen when some ghosts have long names. Names longer than the specified number of characters are truncated and followed by "...".<br>
  A lower value may be useful if you have a small screen.
- **Maximum number of recent items to remember (2-255)**<br>
  Sets the number of entries kept in the recent items history. Items launched or used before that limit are removed.
- **Show during Flip3D (Vista or later)**<br>
  Keeps characters and balloons visible while switching windows with Flip3D. Use this if you want characters to remain visible at all times.
- **Show character windows on the taskbar**<br>
  Character windows are not normally shown on the taskbar, but you may want to show them to use features such as jump lists and previews on Windows 7 and later.<br>
  Enable this option to use those features.
- **Minimize when a full-screen app starts**<br>
  Automatically minimizes ghosts when you start a full-screen application, such as a game.
- **Show character windows on all virtual desktops (Win10 or later)**<br>
  Shows character windows on all virtual desktops, regardless of which virtual desktop is selected in Windows 10 or later.
- **Bring non-character windows to the front when clicking a character**<br>
  Windows that do not belong to a specific character display, such as Explorer and log windows, also come to the front when you click a character.<br>
  Leave this ON in normal use, as windows can easily get lost behind other windows.
- **High DPI support \[SSP restart required\]**<br>
  Improves SSP's display in high DPI environments. You must restart SSP after changing this setting.
- **Automatically move off-screen windows onto the screen**<br>
  Automatically moves shells within the bounds of available monitors when the monitor resolution changes, a monitor is turned off, or the monitor configuration differs from the previous launch.<br>
  Turning this setting off may resolve various issues in multi-monitor environments, but you will need to reset positions manually if windows move off-screen.

### Translucent windows

These settings use the Windows feature for translucent windows, also known as "Layered Window", introduced in Windows 2000.<br>
It is enabled by default when available.

- **Use crossfader**<br>
  Uses fade-in and fade-out effects to gradually transition between character expressions or when showing and hiding balloons and other elements.
- **Increase transparency while dragging**<br>
  Reduces the opacity of character windows while dragging them so that you can see what is underneath more easily.
- **(Character/balloon/Calendar transparency settings)**<br>
  Move the sliders to adjust the transparency of each window.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" button at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" button at the top right of the dialog does the same.
