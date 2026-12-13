# Basic usage: RSS/Headlines

This feature lets ghosts speak summaries of updates from websites on the Internet. These updates are called “headlines”.

Several are included when you install SSP, and you can add more.<br>
Some cover well-known sites, while others report updates from personal websites, so give them a try.

SSP also supports reading RSS feeds aloud.<br>
For sites that support RSS, you may prefer to use that.

## Check headlines/RSS

By default, the feature that automatically checks headlines at regular intervals (automatic polling) is off.<br>
To change the interval or turn on automatic checking, use “[Connection (2)](../config/conn2.md)” in Preferences.

Whether automatic checking is on or off, you can select and retrieve a specific headline or RSS feed.<br>
Choose one from “RSS/Headline” in the [right-click menu](rclick.md).

## Add a headline sensor

A component that retrieves headlines is called a headline sensor.<br>
Headline sensors are distributed just like ghosts and shells. Simply **drop** the downloaded file onto a character. If its contents are not damaged, it will be ready to use immediately.<br>
For instructions on dropping files, see “[Add content](add.md#追加の基本)”.

## Add RSS

SSP supports “RSS” and “Atom”, which are mechanisms (feeds) for reporting updates to websites, blogs, and similar sources.<br>
The supported specifications are as follows.

- RSS 0.9x / 2.0
- RSS 1.0
- Atom 0.3 / 1.0

There are several ways to add a feed to SSP.

- Drag and drop an icon labeled RSS or Atom from a site onto a character.
- Drag and drop the URL of an RSS-enabled site directly from your browser's address bar or a link onto a character (automatic recognition using RSS Auto Discovery).
- Enter one of the URLs above, for example by pasting it into the “Address bar”, which you can open from “Utilities” in the right-click menu.

Depending on how each site is written, all methods produce roughly the same result.
