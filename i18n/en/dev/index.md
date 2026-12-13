# Developer help

This guide introduces SSP's developer features for ghosts and other content, along with a few tips.

Have you spent time with ghosts and found yourself wanting to make one too?<br>
Or perhaps you installed SSP with the intention of creating a mascot app from the start.<br>
Even if you're more interested in making content such as balloons or shells than ghosts, you should find useful information here.

Unfortunately, SSP's help alone won't teach you much about how to create these things.<br>
This document is intended primarily to explain SSP's features.<br>
However, to give you a starting point, we've also prepared a [Links](links.md) page and an [FAQ](faq.md). Use them as a gateway to explore other resources.

## Getting started

In Preferences, open [General](../config/ippan.md) and turn on "Enable developer features".<br>
The first time you turn it on, a confirmation message warns that you may encounter major spoilers for ghosts. Read it and select "Yes" to continue.

The following will then become available:

- The [Development/Other](../config/dev.md) page in Preferences
- Three items in the right-click menu's [Utilities](../functions/index.md): Script log, Development palette, and Force exit restricted mode
- Keyboard shortcuts: Script log (Ctrl - L), Development palette (Ctrl - Shift - D), Script input (Ctrl - S), and Surface test (Ctrl - T)
- "Development options" in [Ghost preferences](../config/eachghost.md) and its [default settings](../config/ghost2.md)
- Error log notifications (balloons from the system tray icon) will also appear for less severe errors.

The first time you turn it on, recommended settings for developers are also applied (some of the settings under "Adjusting settings" below).

## Adjusting settings

The following settings are recommended during development. Settings applied in "Getting started" are marked accordingly.

### Preferences - [Ghost (1)](../config/ghost.md)

- **Update check method**<br>
  <strong>Strict (SSP default)</strong>.

### Preferences - [Development/Other](../config/dev.md)

- **Create update files and NARs when a folder is dropped**<br>
  **ON** (applied the first time you turn on developer features).<br>
  This makes it easy to create update files and NARs.
- **Exclude read-only files from updates**<br>
  **ON**.<br>
  This is a precaution to keep unnecessary files out of updates.
- **Hide when a surface does not exist**<br>
  **ON** (applied the first time you turn on developer features).<br>
  Normally, if a script specifies an undefined surface, the ghost displays its default expression (for example, surface0 for the `\0` side).<br>
  This can make surface specification errors hard to spot, so turning this setting on to hide the surface completely makes mistakes easier to notice.
- **Prevent Vanish (uninstall)**<br>
  **ON**.<br>
  This prevents accidents such as inadvertently deleting a ghost under development.<br>
  You may want to turn it off only when testing what happens during uninstallation.
- **Notify errors at or above a specified level**<br>
  **NOTICE**, or at least **WARNING** (WARNING is applied the first time you turn on developer features).<br>
  NOTICE-level notifications can also provide clues to possible errors in your code.
- **Use a version control tool for updates when available**<br>
  **ON** (applied the first time you turn on developer features).<br>
  Using a version control tool can help you recover from serious problems.
- **Use exception handler**<br>
  **OFF** (applied the first time you turn on developer features).<br>
  This setting prevents SSP from stopping and the ghost from terminating unexpectedly when a major error, such as a memory access violation, occurs.<br>
  While useful for users, it can cause developers to miss signs of errors.

### Preferences - [Folders](../config/folder.md)

It is useful to create a folder specifically for development and keep ghosts under development and ghosts with development assistance features together in it.<br>
For that folder, it is a good idea to turn on all checkboxes in [Per-folder settings](../config/folder.md#フォルダ個別設定).<br>
This prevents various events that could cause trouble during testing.<br>
Similar settings can be applied to individual ghosts in the Development palette, but using the folder settings helps prevent oversights.<br>
Of course, this also makes ghosts easier to find when you have many installed.

## Developer features

### 1, Script log

Displays a history of scripts SSP has received and executed, and lets you make the ghost speak them again, copy them, and more.<br>
You can also switch to the error log, which contains a history of error notifications, and other logs.<br>
⇒[Details](scriptlog.md)

### 2, Force exit restricted mode

Forcibly exits modes that restrict certain operations, such as passive mode and induction mode (these modes are normally started and ended by the ghost using Sakura Script).<br>
If these modes are not exited at the appropriate time, they can effectively leave the ghost inoperable, so this feature can be used in such situations.<br>
However, be aware that ending a mode when it is supposed to be active may also lead to unexpected operations or behavior, potentially causing further problems.<br>
Therefore, rather than using this feature routinely as an emergency measure, it is best used during development to identify and fix problems that prevent modes from ending normally.

### 3, Development palette

Opens a window for controlling settings and tools that are very useful during development.<br>
These include balloon tests, surface tests, virtual changes to the current time, SHIORI communication logs, and update event tests.<br>
⇒[Details](palette.md)

## Development links

Various sites and resources useful for creation and development.<br>
⇒[Development links](links.md)

## Development FAQ

Basic development questions, how to handle problems, and more.<br>
⇒[Development FAQ](faq.md)
