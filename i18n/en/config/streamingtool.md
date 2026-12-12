# Preferences: Streaming

This page describes the Streaming page of the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

These settings are for using a ghost as an aid for video streaming and similar activities. Configure them when using capture or audio-linked features with streaming software.

## Settings

- **Make characters easier to capture with streaming tools**<br>
  Makes ghost character windows easier to capture with streaming tools such as OBS.<br>
  This changes how the windows are displayed, making them easier for window capture in streaming software to recognize.
- **Make balloons easier to capture with streaming tools too**<br>
  Makes ghost balloons (speech bubbles) easier to capture with streaming tools.<br>
  Turn this on if you want to include balloons in your stream.
- **Automatically animate the mouth when audio is detected**<br>
  Detects audio input from the microphone and automatically animates the ghost's mouth.<br>
  The character's mouth moves in sync with audio during a stream, allowing for more natural expression.
- **Select audio input**<br>
  Select the audio input device (microphone) used for mouth animation.<br>
  Choose a microphone from the list of audio input devices available on your system.
- **Audio level**<br>
  Adjusts the sensitivity of mouth animation.<br>
  Use the audio level bar to check the current input volume while adjusting the sensitivity.<br>
  If sensitivity is too high, background noise will trigger mouth animation; if it is too low, the ghost will not respond to your voice.
- **Display ghosts inside a single window**<br>
  Displays ghosts inside a window rather than placing them directly on the desktop (Window mode).<br>
  This allows you to capture the window and prevents the ghosts from affecting the rest of the desktop.<br>
  ⇒ For details, see the [Window mode](../functions/windowmode.md) page.
- **One window for all ghosts / One window per ghost**<br>
  Choose how windows are assigned.<br>
  "One window for all ghosts" places all running ghosts together in one window (default).<br>
  "One window per ghost" creates a separate window for each ghost.

!!! tip "ヒント"

    You can also switch Window mode from Options in the [right-click menu](../howto/rclick.md) or from the window's own Operations menu.<br>
    You cannot switch modes while a ghost is loading; the check mark will revert to its previous state.

## Usage notes

!!! tip "ヒント"

    Enabling settings for streaming tools may change how windows behave during normal use.<br>
    We recommend turning these settings off when you are not streaming.

!!! tip "ヒント"

    When using audio detection, be aware of possible conflicts between your microphone and other applications.<br>
    Using this feature alongside some streaming or audio software may cause problems accessing the audio device.

!!! tip "ヒント"

    In OBS Studio, select "Capture Method: Windows 10 (1903 and up)" under "Window Capture".<br>
    Other capture methods will not capture it correctly.<br>
    You can capture the window on its own, so no special plugin is required.

## Buttons at the bottom

- **Help**<br>
  Opens the help page for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark at the top right of the dialog does the same.
