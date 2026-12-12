# Preferences: Talk/Balloon

This page describes the Talk/Balloon page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

On this page, you can configure ghost talk timing and balloon controls.

## Settings

- **Message speed**<br>
  Sets the speed at which talk and other messages are displayed. This controls the delay between displaying each character.<br>
  Ghosts usually control their own delays as well, so not all ghosts will talk at the same speed.
- **Talk timeout (default = 15 seconds)**<br>
  Sets how long to wait before automatically closing the balloon during normal talk.
- **Choice timeout (default = 30 seconds)**<br>
  Sets how long to wait before automatically closing the balloon when choices are displayed.
- **Click wait timeout (default = disabled)**<br>
  Sets how long to wait before proceeding without a click when waiting for one.
- **Always display headlines without delays**<br>
  Headline sensor messages are long, so enabling this setting forces them to run in fast-forward mode.<br>
  We recommend enabling this unless it causes problems.
- **Do not time out balloons displaying headlines**<br>
  Balloons displaying headline/RSS content will no longer time out.<br>
  However, ghost functions may still interrupt them.
- **Always display the balloon when online**<br>
  Always displays the main character's balloon when online, so you can interrupt scripts or check the online status.<br>
  We recommend enabling this unless it causes problems.
- **Do not time out while the cursor is over the balloon**<br>
  Disables the automatic removal of the balloon after a set time while the mouse cursor is inside it, such as when you are interacting with it.<br>
  However, this setting may be ignored if the ghost deliberately sets a time limit.
- **Enable fast-forward key**<br>
  Enable this and choose a key to fast-forward script playback (ignore delays) while holding down that key.

### Sound to play when talking

Plays a sound when something is displayed in a balloon.<br>
You may want to specify an audio file if you do not want to miss any talk.

### Balloon controls

You can customize mouse controls for balloons.<br>
Traditionally, a left double-click breaks the script, and a right-click switches the balloon between left and right.

- **Do nothing**<br>
  Does nothing.
- **Same as left-click**<br>
  Treats the action as a single left-click.
- **Script break**<br>
  Interrupts script display and closes the balloon.<br>
  However, the balloon may not close in some cases, such as when choices are displayed.
- **Switch balloon left/right**<br>
  Switches the balloon between the left and right sides.<br>
  Normally, the balloon switches sides automatically if it is about to extend beyond the side of the screen.
- **Adjust balloon position**<br>
  Enters balloon position adjustment mode.<br>
  The balloon follows the cursor until you left-click the balloon.<br>
  This works like dragging a balloon normally, but can be used in environments where dragging does not work well.
- **Show menu**<br>
  Lets you choose an action from a menu each time.

### Old specification support - Normally no configuration is needed

These settings may be needed when using old ghosts.

- **Talk frequency**<br>
  Adjusts how often the ghost talks spontaneously.<br>
  This has no effect on most ghosts, since they manage their own talk timing.
- **Talk about news**<br>
  Sets whether to use the news feature, which reads out the latest information and similar items in turn.<br>
  Normally, you can leave this on.<br>
  This is also an old specification and is no longer supported.

## Buttons at the bottom

- **Help**<br>
  Opens the help page for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the top right of the dialog does the same.
