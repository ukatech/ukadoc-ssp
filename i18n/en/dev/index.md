# Developer Help

This page introduces SSP's developer features for ghosts and other content, along with a few helpful pointers.

Perhaps you've enjoyed spending time with ghosts and now want to create one yourself.<br>
Or perhaps you installed SSP with the intention of making a mascot app from the start.<br>
You may also find useful information here if you're more interested in creating content such as balloons or shells than ghosts.

Unfortunately, SSP's help alone won't tell you much about how to create any of these things.<br>
The text you're reading is primarily intended to explain SSP's features.<br>
However, to give you a starting point, we've also prepared a [Links](links.md) page and a [FAQ](faq.md), so please use them as a gateway to explore other resources.

## Getting Started

In Preferences, open [General](../config/ippan.md) and turn on "Enable developer features".<br>
The first time you turn it on, a confirmation will warn you to be prepared for major spoilers about ghosts. Read the message and select "Yes" to continue.

The following will then become available:

- The [Development/Other](../config/dev.md) page in Preferences
- Three items under [Utilities](../functions/index.md) in the right-click menu: Script log, Development palette, and Force exit restricted mode
- Keyboard shortcuts: Script log (Ctrl - L), Development palette (Ctrl - Shift - D), Script input (Ctrl - S), and Surface test (Ctrl - T)
- "Development options" in [Ghost preferences](../config/eachghost.md) and its [default settings](../config/ghost2.md)
- Error log notifications (balloons from the task tray icon) will also appear for less severe errors.

The first time you turn it on, recommended settings for developers are also applied (some of the items under "Adjusting Settings" below).

## Adjusting Settings

The following settings are recommended during development. Items applied in "Getting Started" are noted below.

### Preferences - [Ghost (1)](../config/ghost.md)

- **Update check method**<br>
  <strong>Strict (SSP default)</strong>.

### Preferences - [Development/Other](../config/dev.md)

- **Create update files and NAR when a folder is dropped**<br>
  **ON** (applied the first time you turn on developer features).<br>
  This makes it easy to create update files and NARs.
- **Exclude read-only files from updates**<br>
  **ON**.<br>
  This is a precaution to prevent unwanted files from being included in updates.
- **Hide when a surface does not exist**<br>
  **ON** (applied the first time you turn on developer features).<br>
  Normally, when a script specifies an undefined surface, the ghost displays its default expression (for example, surface0 for `\0`).<br>
  However, this can make mistakes in surface specifications hard to spot. Turning this setting on hides the surface completely, making mistakes easier to notice.
- **Suppress Vanish (uninstall)**<br>
  **ON**.<br>
  This helps prevent accidents such as accidentally deleting a ghost you're developing.<br>
  You may want to turn it off only when testing what happens during uninstallation.
- **Notify of errors at or above the specified level**<br>
  **NOTICE**, or at least **WARNING** (WARNING is applied the first time you turn on developer features).<br>
  NOTICE-level notifications can also provide clues to possible coding mistakes.
- **Use version control tools for updates when available**<br>
  **ON** (applied the first time you turn on developer features).<br>
  Using version control tools can help you recover from serious problems.
- **Use exception handler**<br>
  **OFF** (applied the first time you turn on developer features).<br>
  This setting prevents SSP from stopping and the ghost from terminating unexpectedly when a serious error occurs, such as a memory access violation.<br>
  While useful for users, it can cause developers to miss signs of errors.

### Preferences - [Folders](../config/folder.md)

It's convenient to create a dedicated folder for development and keep ghosts you're developing, as well as ghosts with features that assist development, together in it.<br>
Then, turn on all the checkboxes under [Folder-specific settings](../config/folder.md#フォルダ個別設定) for that folder.<br>
This prevents various events that could cause trouble if they occur during testing.<br>
Similar settings can be applied to individual ghosts in the Development palette, but folder settings help prevent oversights.<br>
Of course, this also makes ghosts easier to find when you have many installed.

## Developer Features

### 1, Script log

Displays the history of scripts received and executed by SSP, and lets you make the ghost speak them again, copy them, and more.<br>
You can also switch to the error log, which contains the history of error notifications.<br>
⇒[Details](scriptlog.md)

### 2, Force exit restricted mode

Forcibly exits modes that restrict certain operations, such as passive mode and induction mode (these modes are normally started and ended by the ghost using Sakura Script).<br>
If these modes are not exited at the appropriate time, they can leave SSP effectively inoperable, so this feature is useful in such situations.<br>
However, be aware that exiting a mode when it should still be active may allow unexpected operations or behavior and cause further problems.<br>
Therefore, rather than using this feature regularly as an emergency measure, it should primarily be used during development to identify and fix problems that prevent modes from ending properly.

### 3, Development palette

Opens a window for controlling settings and tools that are very useful during development.<br>
These include balloon tests, surface tests, simulated changes to the current time, SHIORI communication logs, and update event tests.<br>
⇒[Details](palette.md)

## Development Links

A collection of sites and resources useful for creating and developing content.<br>
⇒[Development Links](links.md)

## Development FAQ

Questions about the basics of development, how to deal with problems, and more.<br>
⇒[Development FAQ](faq.md)
