# Basic usage: Adding content

## Try adding different content

![Ghost menu immediately after installation](../assets/screenshots/howto/add/2.png)<br>
As shown, a fresh SSP installation normally includes only one ghost (character data): “Emily/Phase4.5”.<br>
Emily/Phase4.5 also has one master shell (character image) set.<br>
You can add ghosts, shells, balloons (speech bubbles), and more later.

![Diagram of the relationship between ghosts, shells, balloons, and other content](../assets/screenshots/howto/add/kinds.svg)

1. A ghost. This is the character's inner workings.
2. A shell. This is the ghost's appearance. A ghost can have multiple shells.
3. A balloon. This is the speech bubble where the ghost's dialogue appears. Balloons are distributed separately from ghosts, so you can choose whichever you like.
4. Plugins and headline sensors. These add features to SSP or retrieve updates from websites.
5. A package file. Ghosts and other content are usually distributed online in this form.

## Adding content: The basics

![Dragging and dropping a package](../assets/screenshots/howto/add/0.png)![Example of a character's reaction during installation](../assets/screenshots/howto/add/1.png)<br>
To add a ghost or other content, **drop** the downloaded (or included) package file onto a character in the running SSP.<br>
Dropping means grabbing a file while holding down the mouse button (dragging), then releasing the button over the desired location.

1. Drag the package file onto the character.
2. Release the button. Installation will begin.
3. When it finishes, the character will tell you the result.

In most cases, you can install content regardless of which ghost is currently displayed.<br>
Some additional content is intended for a specific ghost, but the ghost should tell you when you drop it.

After adding content, check that it appears in the corresponding selection menu.<br>
![Ghost menu after installation](../assets/screenshots/howto/add/3.png)

If dropping is difficult, **right-click** and select “Utilities”→“Open file” to select and open a file as you would by dropping it.<br>
You can also enter a URL under “Utilities”→“Address bar” to download and install the file at that URL.

### About package files

Ghosts and other content are generally distributed as **nar files**, which have the extension `.nar`.<br>
If you enabled “Associate files” during installation (it is enabled by default), you can also add content by double-clicking a nar file.<br>
You can change this setting under “Associate files with SSP” on the “[General](../config/ippan.md)” page of Preferences.

SSP will also install dropped zip or lzh files that do not have the nar extension, as long as they contain content that can be added.

!!! tip "ヒント"

    A nar file is a zip compressed file with a different extension. Change the extension back to `.zip` to view its contents with a standard archive utility.<br>
    You can also add content by placing the files yourself in the content folder (see “[Folders](../config/folder.md)” in Preferences). However, content placed there this way while SSP is running will not appear until you restart SSP.

## Notes on each type of content

### Adding ghosts

Many ghosts are distributed online.<br>
Most are listed on search sites such as “GHOST TOWN”, which is also listed in this help's [links](../about/links.md), so try looking there for a ghost you like.

After adding a ghost, try switching to it using “Change ghost” in the right-click menu.<br>
If you have enough screen space or multiple monitors, you can display multiple ghosts at once using “Call another ghost”.<br>
Ghosts displayed at the same time may even start a conversation with each other.

### Adding balloons

Like ghosts, many balloons are distributed online.<br>
You can use search sites such as “BALLOON TOWN” in the [links](../about/links.md) to find balloons.

After installation, select one under “Balloon” in the right-click menu to change the speech bubble where the ghost's dialogue appears.<br>
Balloon selections are remembered separately for each ghost. You cannot change the balloons for multiple ghosts at once, so select one for each ghost.

### Adding shells

A ghost can have multiple shells.<br>
Switching shells can make it look as if the ghost has changed clothes or transformed.

Many shells are made for a specific ghost.<br>
If a shell was not made for the ghost you dropped it on, a message will appear and the shell will not be installed.<br>
Rarely, some shells are not intended for a specific ghost. Even when using such a shell with multiple ghosts, you must install it separately for each ghost.

After installation, try switching shells under “Shell” in the right-click menu.<br>
Switching shells may change more than just the ghost's appearance: there may also be invisible differences, such as the areas that respond to mouse actions.

As mentioned above, shells are often made for a specific ghost, so search sites that make them as easy to find as ghosts or balloons seem to be less common.<br>
Instead, information about them is usually collected on the ghost's download page.<br>
When downloading a ghost, consider checking whether any additional shells are available.

## Adding other content

There are other types of content you can add as well.

For example, there are [headline sensors](headline.md) that retrieve updates from specific websites, and [plugins](plugin.md) that add features to SSP.<br>
There may also be additional files called “supplements” for specific ghosts.<br>
Their contents vary. For example, this format may be used to distribute optional “what if” stories or features that are not part of the original ghost, leaving it up to users whether to install them.

The installation method is the same for all of these. You can install them by dropping them onto a ghost, for example.
