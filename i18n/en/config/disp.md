# Preferences: Display

This page explains the Display page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

Use this page to configure display settings.

## Settings

- **Do not change the cursor (takes effect the next time a ghost is loaded)**<br>
  When enabled, the mouse cursor will not change, even if the balloon includes a mouse cursor.<br>
  Enable this if you do not want balloons to change the mouse cursor.
- **Desktop bottom offset (0 is normally fine)**<br>
  Specify how many pixels to offset the character from the bottom of the desktop.<br>
  For example, you can use this to prevent the character from being hidden behind the taskbar when “Automatically hide the taskbar” is enabled. Negative values are also allowed.
- **Fit menu width to background image**<br>
  Normally, the menu is only as wide as its items, but this setting adjusts it to the width of the menu image included with the ghost.<br>
  This makes the entire ghost menu image visible.
- **Show preview images when selecting menu items**<br>
  Shows preview images (thumbnail.png), where available, when selecting items in right-click menus such as those for changing or calling ghosts, changing shells, and changing balloons.<br>
  In the \[—\] state, previews appear only in menus. In the \[✓\] state, they also appear when you hover the mouse over items in Explorer. The default is \[✓\].
- **Vertical menu padding (default: 2)**<br>
  Set the padding for each row of the right-click menu.<br>
  A value of 2 matches the spacing of Windows menus, but you can change it as needed to improve readability. Values from 0 to 10 are allowed.
- **Group some menus into submenus**<br>
  If you have configured multiple folders in [Preferences: Folders](folder.md), enable this to group menu items by folder.<br>
  This applies to all menus with configurable folders, including ghosts and balloons. It is enabled by default.<br>
  This can help you organize the display if you have many ghosts installed.
- **Maximum character count in ghost and balloon menus (5-255)**<br>
  This prevents menus from filling the screen when some ghosts have long names. Names exceeding the specified character count are truncated and followed by "...".<br>
  If your screen is small, you may want to set a lower value. The default is 25 characters.
- **Maximum number of recently used items to remember (2-255)**<br>
  The number of entries to keep in “Recently used.” Items launched or used before this limit are removed from the history.
- **Show during Flip3D (Vista or later)**<br>
  Keeps the character and balloon visible while switching windows with Flip3D. Use this if you want the character to remain visible at all times.
- **Show character window on the taskbar**<br>
  Shows the window containing the character on the taskbar. You may want to enable this to use jump lists or previews.<br>
  It is enabled by default on Windows 7 and later. It is not available in Wine.
- **Minimize when a full-screen app starts**<br>
  Automatically minimizes the ghost when an application that uses full-screen display, such as a game, starts.
- **Show character window on all virtual desktops (Win10 or later)**<br>
  Shows the character on all virtual desktops, regardless of which virtual desktop is active in Windows 10 or later.<br>
  When “Show character window on the taskbar” is off, this option is checked and cannot be changed. In this case, the character window does not appear on the taskbar and is shown on all virtual desktops.
- **Bring other windows to the front when clicking the character**<br>
  Windows that do not belong to a particular character display, such as Explorer and log windows, are also brought to the front when you click the character.<br>
  Normally, leave this on, as windows can easily become lost behind others.
- **High DPI support \[SSP restart required\]**<br>
  Improves SSP's display in high-DPI environments. You must restart SSP after changing this setting.
- **Automatically move off-screen windows onto the screen**<br>
  Automatically moves shells within the bounds of available monitors when the monitor resolution changes, a monitor is turned off, or the monitor configuration differs from the previous session.<br>
  Turning this off may resolve various issues in multi-monitor setups, but you will need to reset the position manually if a shell moves off-screen.

### Translucent windows

These settings use the translucent window feature introduced in Windows 2000, also known as “Layered Window.”<br>
When available, these settings are enabled by default (except “Use crossfader”).

- **Use crossfader**<br>
  Uses a gradual fade-in and fade-out effect when the character's expression changes or a balloon is shown or hidden.<br>
  This checkbox has 3 states. In the \[✓\] state, fading is used for both the character and balloon. In the \[—\] state, fading is used only for character changes. When unchecked, fading is not used. It is disabled by default.
- **Increase transparency while dragging**<br>
  Reduces the opacity of the character window while dragging it, making it easier to see what is underneath.
- **(Main window/balloon/Calendar transparency settings)**<br>
  Move the sliders to adjust the transparency of each window.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark in the upper-right corner of the dialog does the same.
