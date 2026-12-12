# Developer help

This guide introduces SSP's developer features for ghosts and other content, along with some practical tips.

If you've been playing with ghosts and want to try making your own, this guide is for you.<br>
It's also for those who installed SSP with the intention of creating a mascot app from the start.<br>
And if you're more interested in creating content such as balloons or shells than ghosts, you should find useful information here too.

Unfortunately, SSP's help alone will tell you very little about how to create anything.<br>
This text is intended primarily to explain SSP's features.<br>
To help you get started, though, we've also provided a [Links](links.md) page and an [FAQ](faq.md), so please use them as a starting point to explore other resources.

## What to do first

In Preferences, open [General](../config/ippan.md) and turn on “Enable developer features.”<br>
A dialog may appear the first time you turn it on; follow the prompts to continue.

This unlocks the [Development/Other](../config/dev.md) settings and adds several items to Utilities in the right-click menu.<br>
It also adds settings to [Ghost preferences](../config/eachghost.md) and its [default settings](../config/ghost2.md).

## Adjusting settings

The following settings are recommended during development.

### Preferences - [Ghost (1)](../config/ghost.md)

- **Update check method**<br>
  <strong>Strict (SSP default)</strong>.

### Preferences - [Development/Other](../config/dev.md)

- **Create update files or NAR when a folder is dropped**<br>
  **ON**.<br>
  This makes it easy to create update files and NAR archives.
- **Exclude read-only files from updates**<br>
  **ON**.<br>
  This is a precaution to prevent unnecessary files from being included in updates.
- **Hide when a surface does not exist**<br>
  **ON**.<br>
  Normally, if a script specifies an undefined surface, the ghost displays its default expression (for example, surface0 for the `\0` side).<br>
  This can make surface specification mistakes hard to notice, so turning this setting on makes them easier to spot by hiding the surface entirely.
- **Suppress Vanish (uninstall)**<br>
  **ON**.<br>
  This prevents accidents such as accidentally deleting a ghost you are developing.<br>
  You may want to turn it off only when testing what happens during uninstallation.
- **Notify errors at or above the specified level**<br>
  **NOTICE**.<br>
  NOTICE-level notifications can also provide clues about possible coding mistakes.
- **Use version control tools for updates when available**<br>
  **ON**.<br>
  Using version control tools can help you recover from serious problems.
- **Use exception handler**<br>
  **OFF**.<br>
  This setting prevents SSP from stopping and the ghost from ending unexpectedly when a major error such as a memory access violation occurs.<br>
  This is useful for users, but it can cause developers to miss signs of errors.

### Preferences - [Folders](../config/folder.md)

It is convenient to create a folder specifically for ghosts under development and keep them together with ghosts that provide development tools.<br>
For that folder, it is a good idea to turn on all the checkboxes in its individual folder settings.<br>
This prevents various events that could cause problems if they occur during testing.<br>
Similar settings can be applied to individual ghosts using the development palette described below, but the folder settings help prevent oversights.<br>
Of course, this also makes ghosts easier to find when you have many installed.

## Developer features

### 1,Script log

Displays a history of scripts received and executed by SSP, and lets you make the ghost speak them again, copy them, and more.<br>
You can also switch to the error log, which contains a history of error notifications.<br>
⇒[Details](scriptlog.md)

### 2,Force exit restricted modes

Forces an exit from modes that restrict certain operations, such as passive mode and induction mode (these modes are normally started and ended by the ghost using Sakura Script).<br>
If these modes are not ended at the appropriate time, they can leave the ghost effectively inoperable, so this feature can be used in such situations.<br>
However, be aware that ending a mode when it should still be active can allow unexpected operations or behavior, potentially causing further problems.<br>
Therefore, rather than using this feature regularly as an emergency measure, it should primarily be used during development to identify and fix problems that prevent modes from ending properly.

### 3,Development palette

Opens a window for controlling settings and tools that are very useful during development.<br>
⇒[Details](palette.md)

## Development links

A variety of sites and resources useful for creation and development.<br>
⇒[Development links](links.md)

## Development FAQ

Basic development questions and how to deal with problems.<br>
⇒[Development FAQ](faq.md)
