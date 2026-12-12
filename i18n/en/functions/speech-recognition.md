# Speech recognition

This is SSP's built-in speech recognition feature.<br>
It cannot recognize free-form speech, but it reliably responds to voice commands.

In [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences, you can select the recognition engine and train it to improve accuracy.

!!! tip "ヒント"

    For information on having a ghost's dialogue read aloud, see [Voice synthesis](speech-synthesis.md).

## Getting started

1. Connect a microphone to your computer (a headset is also fine).
2. Select “Utilities”→“Speech recognition” from the right-click menu. A small window called the Speech recognition palette opens.
3. Speak into the microphone and check that the volume meter on the palette moves. If it does not, check “Audio input source” under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences to make sure the correct microphone is selected.
4. Now speak to your ghost in the order described under “Basic operation” below.

Speech recognition works only while the palette is open. Closing the palette stops speech recognition. You can close it using:

- The “×” at the top right of the palette
- The Esc key
- “Utilities”→“Speech recognition” again

If you exit SSP while the palette is open, it will open automatically and resume recognition the next time you start SSP. Close it before exiting if you no longer need it.<br>
The palette's position is saved.

When you open or close the palette, the ghost receives `OnVoiceRecognitionStatus`.

!!! tip "ヒント"

    If speech recognition is unavailable, for example because no recognition engine is installed on your computer, nothing will be recognized when you open the palette. In this case, the speech recognition settings in Preferences will also be grayed out.

## Understanding the palette

![Diagram of the Speech recognition palette](../assets/screenshots/functions/speech-recognition/palette.svg)

The palette has three sections: “Conversation partner,” “Request,” and “Selection,” followed by a volume meter and status display.<br>
The section with a black label and the colored field show what you should say now.

- **Conversation partner**<br>
  Shows who you are speaking to (in the form “character name | ghost name”).
- **Request**<br>
  Shows the words of the balloon choice most recently recognized.
- **Selection**<br>
  Shows a list of options when you choose something from “Menu.” The palette expands downward to show the list only while this section is in use.
- **Volume meter**<br>
  Shows the volume of the sound entering the microphone. If it does not move when you speak, your voice is not being picked up.
- **Status display at the bottom right**<br>
  Shows the last words recognized. You can use it to check whether what was heard differs from what you intended to say.<br>
  It shows “\[Ready\]” immediately after startup, and briefly shows “\[Update/Pause\]” or “\[ModeChange/Pause\]” when choices are updated or the active section changes. It does not listen during this time. Wait a moment and speak again.

## Basic operation

When you start, the “Conversation partner” field is colored and the other sections are inactive.<br>
First, clearly say the name of the person you want to speak to.

The sequence is “Call a conversation partner → Make a request (→ Choose a selection if necessary).”<br>
Example: Call “Emily” → Say “Menu, Shell” → Say “3” from the displayed list → Emily's shell changes.

The words that can be recognized depend on the section. Only words for the currently active section are recognized.

| Section | Recognized words |
|---|---|
| Conversation partner | The conversation partner's name |
| Request | Choices and anchors, “Menu, ...”, “Cancel”, another conversation partner's name |
| Selection | List items, numbers, “Next,” “Previous,” “Forward,” “Back,” “Cancel” |

### Conversation partner

This is the name of the person you want to respond to your voice commands. Say any of the following names belonging to a **currently running ghost** to address that person.

- The ghost's name
- The main character's name (`\0`)
- The subcharacter's name (`\1`) …… Calling this name addresses the ghost's **subcharacter**.

Example: For Emily/Phase4.5, say “Emily,” “Teddy,” or “Emilio.” Usually, “Emily” is best.<br>
When you call a name, the conversation partner appears in the field and the palette moves to the “Request” section.

The ghost receives the words you called as `OnVoiceRecognitionWord` (Reference0 is 0 for the main character and 1 for the subcharacter). If the ghost supports this event, a menu appears in the balloon when you call its name. If the ghost does not respond to the event, the result is the same as double-clicking the character.

The list of names you can call is automatically updated when ghosts start or exit. Calling the name of a ghost that is not running has no effect. If your conversation partner's ghost exits, the palette returns to the “Conversation partner” section.

### Request

Say what you would like the ghost to do. The following requests can be recognized.

| What to say | Function |
|---|---|
| A choice or anchor displayed in the balloon | All displayed choices and anchors can be recognized. When one is recognized, it is selected. The recognized words are automatically updated as choices appear and disappear. |
| “Menu, Shell” | Change shell ⇒ proceed to “Selection” |
| “Menu, Change ghost” | Change ghost ⇒ proceed to “Selection” |
| “Menu, Call another ghost” | Call a ghost ⇒ proceed to “Selection” |
| “Menu, Balloon” | Change balloon ⇒ proceed to “Selection” |
| “Cancel” | Cancel the request and return to “Conversation partner” |
| Another conversation partner's name | Switch the conversation partner to that person. |

Say “Menu” and the item name together. Use the names shown in the right-click menu, such as “Shell” and “Balloon.” If you change SSP's display language, use the names in that language.<br>
Say “Cancel” to cancel the request and return to the conversation partner section. To change conversation partners, you can also call the new partner's name directly without saying “Cancel.”

The ghost receives the words of a choice as `OnVoiceRecognitionWord`. If the ghost responds to this event, its response takes priority. If it does not respond, the choice is selected.<br>
If the words of a choice are the same as “Cancel,” the choice takes priority.

### Selection

This section appears when there are further choices, such as after selecting “Menu, Shell.”<br>
Say the choice shown in the list or one of the special commands below. Conversation partner names are not recognized in this section. To change partners, first say “Cancel” to go back.

- The list displays up to 10 items per page, with number icons from 1 to 10. Longer lists are split into pages.
- The “Change ghost” and “Call another ghost” lists contain installed ghosts, not just running ones. You can select a ghost by its name or by the name of its main character or subcharacter.
- The “Shell” list contains shells for your conversation partner's ghost. The “Balloon” list contains installed balloons.
- After you make a selection, the palette returns to the conversation partner section for “Change ghost,” or to the “Request” section otherwise.

| What to say | Function |
|---|---|
| A number (pronounced in Japanese) | Say the number matching the number icon at the start of an item to select it. |
| “Tsugi e” (Next), “Mae e” (Previous) | Turn the choices page. “Next” appears in the list only when there is a next page, and “Previous” only when there is a previous page. |
| “Saki e” (Forward), “Modoru” (Back) | Move through choices 10 pages at a time. “Forward” appears in the list only when there are pages beyond the next 10, and “Back” only when you are on page 11 or later. |
| “Cancel” | Cancel the selection and return to “Request” |

“Next,” “Previous,” “Forward,” and “Back” are Japanese words regardless of SSP's display language. “Cancel” uses the word corresponding to the display language.

## If recognition is not working well

- Check whether the volume meter moves. If it does not, the microphone may not be selected or may be muted. Check “Audio input source” and the microphone volume in Windows sound settings.
- Speech is more likely to be recognized if you speak clearly and in one breath in a quiet place. Say long names without breaking them up.
- If your environment supports training the recognition engine to learn your voice, run it from [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences to improve recognition.
- Check that you called the correct name. Only the names of running ghosts are recognized.
- If choices are displayed but your words are not recognized, the system may be updating immediately after the choices appear and unable to listen. Wait a moment and try again.
