# Preferences: Streaming

This page explains the Streaming page in the dialog opened by selecting Preferences from the Options submenu of the right-click menu.

These settings are for using a ghost as an aid when streaming video and similar content. Configure them if you want to capture the ghost with streaming software or animate it in response to audio.

## Settings

- **Make the character easier to capture with streaming tools**<br>
  Makes the ghost's character window easier to capture with streaming tools such as OBS.<br>
  The character window is treated as a window shown on the taskbar, making it easier for streaming software's window capture to recognize it.<br>
  This option is unavailable while Window mode is on.
- **Make balloons easier to capture with streaming tools too**<br>
  Makes the ghost's balloon (speech bubble) easier to capture with streaming tools.<br>
  Turn this on if you also want to include the balloon in your stream. As with the character option, it is unavailable while Window mode is on.
- **Automatically animate the mouth when audio is detected**<br>
  Detects audio input from the microphone and automatically animates the ghost's mouth.<br>
  This makes the character's mouth move in response to your voice during a stream, allowing for more natural expression.
- **Audio input selection**<br>
  Select the audio input device (microphone) used for mouth animation.<br>
  Choose a microphone from the list of audio input devices available on your system. Select "(Auto)" to use the default Windows input device.<br>
  This option is available only when "Automatically animate the mouth when audio is detected" is checked.
- **Audio level**<br>
  Adjust the sensitivity of mouth animation.<br>
  Adjust the sensitivity while checking the current input volume on the audio level bar. The slider position sets the volume threshold at which mouth animation begins. The bar changes color while the input volume exceeds the threshold. This setting can be adjusted only when "Automatically animate the mouth when audio is detected" is checked.<br>
  If the sensitivity is too high, background sounds will trigger mouth animation; if it is too low, the ghost will not respond to your voice.
- **Display ghosts inside a window**<br>
  Displays ghosts within a window instead of placing them directly on the desktop (Window mode).<br>
  This lets you capture the window and prevents the ghosts from affecting the rest of the desktop.<br>
  ⇒For details, see the [Window mode](../functions/windowmode.md) page.
- **One window for all ghosts / One window per ghost**<br>
  Choose how to arrange the windows.<br>
  "One window for all ghosts" arranges all running ghosts in a single window (the default).<br>
  "One window per ghost" creates a separate window for each ghost.<br>
  You can change this selection even while Window mode is off; it will take effect the next time you turn Window mode on.<br>
  Window mode is not available on Windows 7 or earlier. When it is unavailable, these three options cannot be selected.

!!! tip "ヒント"

    You can also toggle Window mode from Options in the [right-click menu](../howto/rclick.md) or from the window's own "Operations" menu.<br>
    You cannot toggle it while a ghost is loading; the check mark will revert to its previous state.

## Usage notes

!!! tip "ヒント"

    Enabling settings for streaming tools may change how windows behave during normal use.<br>
    We recommend turning these settings off when you are not streaming.

!!! tip "ヒント"

    When using audio detection, be aware of potential conflicts between your microphone and other applications.<br>
    Using it at the same time as some streaming or audio software may cause problems accessing the audio device.

!!! tip "ヒント"

    In OBS Studio, select "Capture Method: Windows 10 (1903 and up)" under "Window Capture".<br>
    Other capture methods will not capture it correctly.<br>
    Because the window can be captured on its own, no special plugin is required.

## Buttons at the bottom

- **Help**<br>
  Opens the help for the current page in the Preferences dialog (that is, this page).<br>
  The "?" icon at the top right of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" icon at the top right of the dialog does the same.
