# Settings: Talk/Balloon

This page describes the Talk/Balloon page in the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure ghost talk timing and balloon controls.

## Settings

- **Message speed**<br>
  Sets the speed at which talk and other text is displayed, by adjusting the delay between characters.<br>
  Ghosts normally control their own delays, so this will not make all ghosts talk at the same speed.
- **Talk timeout (default = 15 seconds)**<br>
  Sets how long to wait before automatically closing the balloon during normal talk.
- **Choice timeout (default = 30 seconds)**<br>
  Sets how long to wait before automatically closing the balloon when choices are displayed.
- **Click-wait timeout (default = disabled)**<br>
  Sets how long to wait for a click before continuing automatically.
- **Always read headlines without delays**<br>
  Headline sensor text is long, so this setting forces it to run in fast-forward mode.<br>
  We recommend enabling this unless it causes problems.
- **Do not time out balloons displaying headlines**<br>
  Balloons displaying headline/RSS content will not time out.<br>
  However, they may still be interrupted by ghost functions.<br>
  This checkbox has 3 states. When checked \[✓\], it disables talk and choice timeouts while reading headlines. When unchecked, it resets the timeout settings to their defaults during headline reading. The default state \[—\] leaves the timeout settings unchanged.
- **Always show the balloon when online**<br>
  Always displays the main balloon when online, so you can interrupt the script or check the online status.<br>
  We recommend enabling this unless it causes problems.
- **Do not time out while the cursor is over the balloon**<br>
  Disables automatic balloon closure while the mouse cursor is inside the balloon, such as when you are interacting with it.<br>
  However, this setting may be ignored if the ghost deliberately sets a time limit.
- **Enable fast-forward key**<br>
  Enable this and select a key to fast-forward script playback (ignoring delays) while holding that key. This is enabled by default, with Ctrl as the key. You can select a key only when the checkbox is checked.

### Sound to play when talking

Plays a sound when something is displayed in the balloon.<br>
Specify a sound file if you do not want to miss any talk.

Enter the path to a sound file directly, or use the “Browse...” button to select a wav, mid, or mp3 file. Use “None” to clear the selection and “Play” to test the selected sound.

### Balloon controls

You can customize how the balloon responds to mouse actions.<br>
Select an action from the following for each of “Left double-click” and “Right-click”. By default, a left double-click breaks the script, and a right-click displays the menu. Previously, right-clicking switched the balloon between left and right.

- **Do nothing**<br>
  Does nothing.
- **Same as left-click**<br>
  Treats the action as a single left-click.
- **Script break**<br>
  Interrupts the script display and closes the balloon.<br>
  However, the balloon may not close in some cases, such as when choices are displayed. If the ghost prohibits script breaks, assigning this action directly to a left double-click or right-click will not interrupt it. Selecting it from “Show menu” will interrupt it.
- **Switch balloon left/right**<br>
  Switches the balloon's direction between left and right.<br>
  Normally, the balloon also switches sides automatically if it would extend beyond the edge of the screen.
- **Adjust balloon position**<br>
  Enters balloon position adjustment mode.<br>
  The balloon follows the cursor until you left-click it.<br>
  This works like dragging a balloon normally, but can be used in environments where dragging does not work well.
- **Show menu**<br>
  Lets you choose an action from a menu each time. The menu lists the actions here except “Show menu”.
- **Move ghost**<br>
  Moves the mouse cursor to the center of the character window and lets you drag the character to move it.

### Old specification support - Normally no configuration is needed

These settings may be needed when using older ghosts.

- **Talk frequency**<br>
  Adjusts how often the ghost talks spontaneously.<br>
  This has no effect on most ghosts, because they manage their own talk timing.
- **Talk about news**<br>
  Sets whether to use the news feature, which reads the latest information and other items in turn.<br>
  Normally, you can leave this ON.<br>
  This is also an old specification and is no longer supported.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The “?” mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The “×” mark at the top right of the dialog does the same.
