# Speech recognition

This is SSP's built-in speech recognition feature.<br>
It cannot recognize arbitrary sentences, but it reliably follows spoken commands.

In Preferences, under [Speech recognition/Voice synthesis](../config/dictation.md), you can select the recognition engine and train it to improve accuracy.

!!! tip "ヒント"

    For the feature that reads ghost dialogue aloud, see [Voice synthesis](speech-synthesis.md).

## Getting started

1. Connect a microphone to your computer (a headset is also fine).
2. Select “Functions”→“Speech recognition” from the right-click menu. A small window labeled “Speech recognition” (the palette) opens.
3. Speak into the microphone and check that the volume meter on the palette moves. If it does not, check “Voice input source” under [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences to make sure the correct microphone is selected.
4. Follow the steps under “Basic operation” below to speak to a ghost.

Speech recognition works only while the palette is open. Closing the palette stops speech recognition. You can close it in any of the following ways:

- Click “×” at the top right of the palette.
- Press the Esc key.
- Select “Functions”→“Speech recognition” again.

If you quit SSP with the palette open, it will open automatically and resume recognition the next time you start SSP. Close it before quitting when you no longer need it.<br>
The palette's position is remembered.

When you open or close the palette, the ghost receives `OnVoiceRecognitionStatus`.

!!! tip "ヒント"

    If speech recognition is unavailable, for example because no recognition engine is installed on your computer, nothing will be recognized even if you open the palette. In that case, the speech recognition settings in Preferences will also be grayed out.

## Understanding the palette

![Diagram of the speech recognition palette](../assets/screenshots/functions/speech-recognition/palette.svg)

The palette has three sections: “Conversation partner,” “Request,” and “Content,” followed by a volume meter and a status display.<br>
The section whose label is black and the highlighted field show what you can say at any given time.

- **Conversation partner**<br>
  Shows who you are speaking to, in the form “Character name | Ghost name.”
- **Request**<br>
  Shows the most recently recognized choice from the balloon.
- **Content**<br>
  Shows a list of options when you select something from a “Menu.” The palette expands downward to show the list only while this section is in use.
- **Volume meter**<br>
  Shows the level of the voice picked up by the microphone. If it does not move when you speak, your voice is not being picked up.
- **Status display at the bottom right**<br>
  Shows the last recognized words. Use it to check whether what was heard differs from what you intended to say.<br>
  It displays “\[Ready\]” immediately after startup, and briefly displays “\[Update/Pause\]” or “\[ModeChange/Pause\]” when choices are updated or the active section changes. It does not listen during these moments. Wait and speak again.

## Basic operation

When you first start, the “Conversation partner” field is highlighted and the others are inactive.<br>
First, clearly say the name of the person you want to speak to.

The sequence is “Call a conversation partner → Make a request (→ Select content if necessary).”<br>
Example: Call “Emily” → Say “Menu Shell” → Say “3” from the displayed list → Emily's shell changes.

The words that can be recognized differ by section. Only words for the currently active section are recognized.

| Section | Recognized words |
|---|---|
| Conversation partner | The conversation partner's name |
| Request | Choices and anchors, “Menu ...,” “Cancel,” another conversation partner's name |
| Content | List items, numbers, “Tsugi e,” “Mae e,” “Saki e,” “Modoru,” “Cancel” |

### Conversation partner

This is the name of the person you want to address with voice commands. Say any of the following for a **currently running ghost** to address that character.

- The ghost's name
- The main character's name (`\0`)
- The sub-character's name (`\1`) ... Calling this name addresses the ghost's **sub-character**.

For example, for Emily/Phase4.5, say “Emily,” “Teddy,” or “Emilio.” “Emily” is usually the best choice.<br>
When you call a name, the person appears in the conversation partner field and the palette advances to the “Request” section.

The words you use to call the character are sent to the ghost as `OnVoiceRecognitionWord` (Reference0 is 0 for the main character and 1 for the sub-character). If the ghost supports this event, a menu appears in the balloon when you call. If the ghost does not respond to this event, the result is the same as double-clicking that character.

The list of names you can call updates automatically when ghosts start or exit. Calling the name of a ghost that is not running has no effect. If the ghost you were speaking to exits, the palette returns to the “Conversation partner” section.

### Request

Say what you want the ghost to do. The following requests are recognized.

| What to say | Function |
|---|---|
| A choice or anchor displayed in the balloon | All displayed choices and anchors can be recognized. When one is recognized, it is selected. The recognized words update automatically as choices appear or disappear. |
| “Menu Shell” | Changes the shell ⇒ proceeds to “Content” selection |
| “Menu Change ghost” | Changes the ghost ⇒ proceeds to “Content” selection |
| “Menu Call another ghost” | Calls another ghost ⇒ proceeds to “Content” selection |
| “Menu Balloon” | Changes the balloon ⇒ proceeds to “Content” selection |
| “Cancel” | Cancels the request and returns to “Conversation partner” |
| Another conversation partner's name | Switches the conversation partner to that person. |

Say “Menu” and the item name together. The item name is the name shown in the right-click menu, such as “Shell” or “Balloon”; when you change SSP's display language, use the name in that language.<br>
Say “Cancel” to cancel the request and return to the conversation partner section. To change conversation partners, you can also call the new partner's name directly without saying “Cancel.”

The words for a choice are sent to the ghost as `OnVoiceRecognitionWord`. If the ghost responds to this event, its response takes priority. If it does not respond, the choice is selected.<br>
If a choice has the same wording as “Cancel,” the choice takes priority.

### Content

This section appears when there are further choices, such as when you select “Menu Shell.”<br>
Say a choice displayed in the list or one of the special commands below. Conversation partner names are not recognized in this section. To change partners, first say “Cancel” to go back.

- The list displays up to 10 items per page, with numbered icons from 1 to 10. Longer lists are split into pages.
- The “Change ghost” and “Call another ghost” lists contain installed ghosts, not just running ones. You can select a ghost by its name or by the name of its main or sub-character.
- The “Shell” list contains the conversation partner ghost's shells. The “Balloon” list contains installed balloons.
- After you make a selection, the palette returns to the conversation partner section for “Change ghost,” or to the “Request” section for other selections.

| What to say | Function |
|---|---|
| A number (spoken in Japanese) | Say the number shown in the icon at the beginning of a choice to select that item. |
| “Tsugi e” (Next), “Mae e” (Previous) | Turns the page of choices. “Tsugi e” appears in the list only when there is a next page, and “Mae e” only when there is a previous page. |
| “Saki e” (Forward), “Modoru” (Back) | Moves through the choices 10 pages at a time. “Saki e” appears in the list only when there are pages beyond the page 10 pages ahead; “Modoru” appears only when you are on page 11 or later. |
| “Cancel” | Cancels the selection and returns to “Request” |

“Tsugi e,” “Mae e,” “Saki e,” and “Modoru” are Japanese words regardless of SSP's display language. Use the word for “Cancel” in the display language.

## If recognition is not working well

- Check whether the volume meter moves. If it does not, the microphone may not be selected or may be muted. Check “Voice input source” and the microphone volume in Windows sound settings.
- Recognition is more likely to work in a quiet place if you speak clearly and in one breath. Say long names without breaking them up.
- If your environment supports “training” the recognition engine to learn your voice, running it from [Speech recognition/Voice synthesis](../config/dictation.md) in Preferences can improve recognition.
- Check that you called the correct name. Only the names of running ghosts are recognized.
- If words are not recognized even though choices have appeared, the palette may still be updating immediately after they appear and may not be listening. Wait a moment and speak again.
