# Glossary

## Ghost

Character data, or the part that makes up its simulated AI.<br>
The ghost governs the character's "personality": it is the "mind" or "soul" that lets the character respond and converse.<br>
However, a "soul" alone cannot take visible form, so the term usually refers to a ready-to-use package that includes a "shell".<br>
Depending on the context, the word can also loosely refer to the genre, much like "Ukagaka" described below.

## Shell

The data for a ghost's character images.<br>
The shell is the visible part responsible for displaying the character. Historically, many shells depicted women, but there are also men, animals, inanimate objects, and "Moeless" shells designed simply for use as information tools.<br>
You can add multiple shells to a ghost and switch between them from the "Shell" menu.

## Balloon

In short, a speech bubble. It is a small window that displays a ghost's dialogue.<br>
Like shells, balloons come in many shapes and styles and are easy to install.

## NAR file

Short for Nanika ARchive, this is a distribution file that packages ghosts, shells, balloons, plugins, and other content for installation. Its extension is `.nar`.<br>
The contents are compressed in zip format, so you can change the extension to `.zip` and inspect them with a standard extraction tool.<br>
In SSP, you can install one by dropping it onto a character. If you have associated the file type with SSP, you can also add it by double-clicking it. For details, see [Adding content](../howto/add.md#パッケージファイルについて).

## Network update

A feature that checks the files making up a ghost or other content for changes over the internet, then downloads and overwrites only the changed files.<br>
This saves users the trouble of repeatedly visiting the distribution site to check for updates and, if one is available, downloading and reinstalling the entire archive.<br>
In addition to ghosts, SSP provides the same feature for shells, balloons, headlines, and plugins.<br>
You can update ghosts from the [right-click menu](../howto/rclick.md). Depending on your [Preferences](../config/ghost.md), you can also update shells and balloons from the right-click menu. All of these, as well as the other types of content, can be updated from [Explorer](../functions/explorer/index.md).

## Headline

A feature that retrieves update information and other content from a specified site and displays it as a list.<br>
The headline feature can be extended with components called headline sensors. SSP recognizes a sensor when you **drop** its package onto the currently displayed ghost, or extract it into the headline folder and exit SSP once.<br>
There is also a feature that automatically checks these headlines at regular intervals, but it is off by default.<br>
Website update feeds such as RSS and Atom can also be read aloud using the same mechanism. For details, see [RSS/Headlines](../howto/headline.md).

## Plugin

A component that adds features to SSP. Many kinds are available, including plugins for freeing memory and monitoring battery status. They are usually provided as Windows DLLs.<br>
You can configure and run installed plugins from "Plugin" in the right-click menu. To install one, drop its NAR file or other package onto a character. For details, see [Plugins](../howto/plugin.md).<br>
A "headline sensor", which retrieves website updates, is a separate component from a plugin and has its own menu ("RSS/Headlines").

## Task tray

The area at the bottom right of the screen, at the right end of the Windows taskbar, where icons for programs running in the background appear. Its official name is the "notification area".<br>
SSP's icon also appears here. If a character moves off-screen or is minimized, **right-click** this icon to open the menu, or **double-click** it to restore the character.<br>
In Windows 11, the icon may be inside the "hidden icons" area (the "^" button).

## Sakura side/Unyuu side

These names are a legacy from the days when the software was called "Nise ○○" and from the default ghost in "Nanika": the main character was named Sakura and the secondary character was named Unyuu.<br>
In SSP's default ghost "Emily", the woman with cat ears is on the "Sakura side" and Teddy, the mysterious creature, is on the "Unyuu side".<br>
The `\h` side/`\u` side, `\0` side/`\1` side, `\p0` side/`\p1` side, main character side/secondary character side, and primary side/partner side all mean the same thing.

## SHIORI

The name for the system used to create a "ghost".<br>
It is usually provided as a Windows DLL, but its design is OS-independent.<br>
SSP notifies SHIORI of events (SHIORI Events), such as starting up, being touched with the mouse, or a change in time. SHIORI responds with what the ghost should say, written in "Sakura Script" described below. YAYA, SATORI, and KAWARI are commonly used SHIORI implementations.

## MAKOTO

A mechanism for replacing certain words in text from ghosts or SSTP communications.<br>
It is used for effects such as changing sentence endings to alter the character's manner of speaking.<br>
It is also usually provided as a Windows DLL, but its design is OS-independent.<br>
Some implementations extend the concept to play music or provide special features.

## SAORI

An external component that can be called by SHIORI. Ghost authors use it to add processing that cannot be written using SHIORI dictionaries alone.<br>
It is usually provided as a Windows DLL and may be bundled with a ghost. If you only use ghosts, you do not need to worry about it.<br>
For information on creating one, see the developer [Links](../dev/links.md).

## SERIKO

Shell animation.<br>
In SSP and Ukagaka, this can refer to the specification for shell animation.

## MAYUNA

The mechanism for changing a shell's outfit.<br>
In SSP and Ukagaka, Dressup is implemented as a type of SERIKO (animation).

## Sakura Script

A string used by ghosts, SSTP, and other features, marked up with tags representing commands such as changing a character's expression, opening a specific URL, or displaying text and images in a balloon.<br>
For example, `\h\s[0]こんにちは。\e` means "set the Sakura side's (`\h`) expression to surface 0 (`\s[0]`), say 'Hello.', and end there (`\e`)".

## Surface

Also written as "surface" in various transliterations.<br>
A part or element equivalent to a single "frame" in a shell or other content containing images, such as a balloon.<br>
In shells, each character expression has a corresponding surface. Dressup and animation are also represented by sequences or combinations of surfaces.

## SSTP

Short for Sakura Script Transfer Protocol. A mechanism for exchanging Sakura Script over a network.<br>
It is also apparently called "poison radio waves".

## Ukagaka

Pronounced "Ukagaka".<br>
Originally, it was an application of the type known as a desktop mascot.<br>
Today, however, the term is also used loosely for the genre or community surrounding character data called "ghosts", including those that run only on compatible applications such as SSP.

## Baseware

A general term for Ukagaka as software and its compatible applications. SSP is one example.<br>
It is called this because it provides the underlying environment in which ghosts run.<br>
As noted above, "Ukagaka" now has a broad and ambiguous meaning, so when referring specifically to Ukagaka as baseware, it is commonly called "MATERIA".<br>
Other baseware is introduced in [Links](links.md#ssp以外のベースウェア).
