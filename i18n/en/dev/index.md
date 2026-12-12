# Developer help

This guide introduces SSP's developer features for ghosts and other content, along with a few tips to get you started.

Perhaps you've been enjoying ghosts and now want to make one yourself.<br>
Or perhaps you installed SSP with the intention of making a mascot app from the start.<br>
You should also find useful information here if you're interested in creating content such as balloons or shells rather than ghosts.

Unfortunately, SSP's help alone explains very little about how to create any of these things.<br>
The text you're reading is intended primarily to explain SSP's features.<br>
However, to help you get started, we've also prepared a [Links](links.md) page and a [FAQ](faq.md), so please use them as a starting point for further exploration.

## Getting started

In Preferences, under [General](../config/ippan.md), turn on "Enable developer features".<br>
A dialog may appear the first time you turn it on; proceed through it as appropriate.

This unlocks the settings under [Development/Other](../config/dev.md) and adds several items to Utilities in the right-click menu.<br>
It also adds options to [Ghost preferences](../config/eachghost.md) and their [default settings](../config/ghost2.md).

## Adjusting settings

The following settings are recommended during development.

### Preferences - [Ghost (1)](../config/ghost.md)

- **Update check method**<br>
  <strong>Strict (SSP default)</strong>.

### Preferences - [Development/Other](../config/dev.md)

- **Create update files or NARs when a folder is dropped**<br>
  **ON**.<br>
  This makes it easy to create update files and nar archives.
- **Exclude read-only files from updates**<br>
  **ON**.<br>
  This helps prevent unnecessary files from being included in updates.
- **Hide surfaces that do not exist**<br>
  **ON**.<br>
  Normally, if a script specifies an undefined surface, the ghost displays its default expression (for example, surface0 on the `\0` side).<br>
  This can make an incorrectly specified surface hard to notice, so turning this setting on makes such mistakes easier to spot by hiding the surface entirely.
- **Suppress Vanish (uninstall)**<br>
  **ON**.<br>
  This prevents accidents such as unintentionally deleting a ghost you're developing.<br>
  You may want to turn it off only when testing uninstall behavior.
- **Notify errors at or above the specified level**<br>
  **NOTICE**.<br>
  NOTICE-level notifications can also provide clues to possible coding mistakes.
- **Use version control tools for updates when available**<br>
  **ON**.<br>
  Using version control tools can help you recover from serious problems.
- **Use exception handler**<br>
  **OFF**.<br>
  This setting prevents SSP from stopping and the ghost from terminating unexpectedly when a serious error, such as a memory access violation, occurs.<br>
  While this is useful for users, it can cause developers to miss signs of errors.

### Preferences - [Folders](../config/folder.md)

It's convenient to create a folder specifically for development and keep ghosts under development together with ghosts that provide development tools.<br>
Then, turn on all the checkboxes in that folder's individual settings.<br>
This prevents various events that could cause problems during testing.<br>
Similar settings can be applied to individual ghosts using the developer palette described below, but folder settings help prevent oversights.<br>
Of course, this also makes ghosts easier to find when you have many installed.

## Developer features

### 1,Script log

Displays a history of scripts that SSP has received and executed, and lets you make the ghost speak them again, copy them, and more.<br>
You can also switch to the error log, which contains a history of error notifications.<br>
⇒[Details](scriptlog.md)

### 2,Force exit restriction modes

Forcibly exits modes that restrict certain operations, such as passive mode and induction mode (these modes are normally started and ended by the ghost using Sakura Script).<br>
If these modes are not exited at the appropriate time, SSP may become effectively inoperable, so this feature can be used in such situations.<br>
However, be aware that exiting these modes when they should still be active can also lead to unexpected operations or behavior and cause further problems.<br>
Therefore, rather than using this feature routinely as an emergency measure, it's best used during development to investigate and fix problems that prevent modes from ending normally.

### 3,Developer palette

Opens a window for controlling a set of switches and tools that are very useful during development.<br>
⇒[Details](palette.md)

## Development links

Various sites and items useful for creation and development.<br>
⇒[Development links](links.md)

## Development FAQ

Basic development questions, how to handle problems, and more.<br>
⇒[Development FAQ](faq.md)
