# Speech recognition

This is SSP's built-in speech recognition feature.<br>
It cannot recognize arbitrary sentences, but it can reliably carry out voice commands.

In Preferences, under “[Speech recognition/Voice synthesis](../config/dictation.md),” you can select the recognition engine and train it to improve accuracy.

!!! tip "ヒント"

    For information on reading a ghost's speech aloud, see the [Voice synthesis](speech-synthesis.md) page.

## Getting started

1. Connect a microphone to your computer (a headset is also fine).
2. Select “Functions”→“Speech recognition” from the right-click menu. A small window (palette) labeled “Speech recognition” opens.
3. Check that the volume meter in the palette moves when you speak into the microphone. If it does not, check “Audio input source” under “[Speech recognition/Voice synthesis](../config/dictation.md)” in Preferences to make sure the correct microphone is selected.
4. Follow the steps under “Basic operation” below to speak to a ghost.

Speech recognition works only while the palette is open. Closing the palette stops speech recognition. You can close it in the following ways:

- Click the “×” in the upper-right corner of the palette
- Press the Esc key
- Select “Functions”→“Speech recognition” again

If you exit SSP with the palette open, it will automatically open and resume recognition the next time you start SSP. Close it before exiting if you no longer need it.<br>
The palette's position is remembered.

When you open or close the palette, ghosts receive `OnVoiceRecognitionStatus`.

!!! tip "ヒント"

    If speech recognition is unavailable, for example because no recognition engine is installed on your computer, nothing will be recognized even if you open the palette. In that case, the speech recognition settings in Preferences will also be grayed out.

## Understanding the palette

![Diagram of the speech recognition palette](../assets/screenshots/functions/speech-recognition/palette.svg)

The palette consists of three stages, “Conversation partner,” “Request,” and “Selection,” with a volume meter and status display below them.<br>
The stage whose label is black and the colored field show you what to say next.

- **Conversation partner**<br>
  Shows who you are speaking to, in the form “Character name | Ghost name.”
- **Request**<br>
  Shows the most recently recognized words from a choice in the balloon.
- **Selection**<br>
  Shows a list of options when you select something from a menu. The palette extends downward to show the list only while this stage is active.
- **Volume meter**<br>
  Shows the volume of the voice entering the microphone. If it does not move when you speak, your voice is not being picked up.
- **Status display in the lower-right corner**<br>
  Shows the last recognized words. Use it to check when the words heard differ from what you intended.<br>
  Immediately after startup, it shows “\[Ready\].” When choices are updated or the stage changes, it briefly shows “\[Update/Pause\]” or “\[ModeChange/Pause\].” It does not listen during this time. Wait a moment and speak again.

## Basic operation

When you start, the “Conversation partner” field is colored and the others are inactive.<br>
First, clearly say the name of the person you want to speak to.

The sequence is “Call a conversation partner → Make a request (→ Choose a selection if necessary).”<br>
Example: Call “Emiri” → Say “Menu Shell” → Say “3” from the displayed list → Emily's shell changes.

The words that can be recognized change at each stage. Only words for the currently active stage are recognized.

| Stage | Recognized words |
|---|---|
| Conversation partner | Conversation partner's name |
| Request | Choices and anchors, “Menu …,” “Cancel,” another conversation partner's name |
| Selection | Items in the list, numbers, “Next,” “Previous,” “Forward,” “Back,” “Cancel” |

### Conversation partner

This is the name of the person you want to give voice commands to. Say any of the following names for a **currently running ghost** to address that person.

- The ghost's name
- The main character's name (`\0`)
- The sub-character's name (`\1`) …… Calling this name addresses the ghost's **sub-character**.

For example, for Emily/Phase4.5, say “Emiri,” “Teddy,” or “Emilio.” “Emiri” is normally the best choice.<br>
When you call a name, the person appears in the conversation partner field and the palette advances to the “Request” stage.

The ghost receives the name you called as `OnVoiceRecognitionWord` (Reference0 is 0 for the main character and 1 for the sub-character). If the ghost supports this event, a menu appears in the balloon when you call it. If the ghost does not respond to this event, the result is the same as double-clicking the character.

The list of names you can call updates automatically when ghosts start or exit. Calling the name of a ghost that is not running has no effect. If the ghost you were speaking to exits, the palette returns to the “Conversation partner” stage.

### Request

Say what you want the ghost to do. The following requests can be recognized.

| What to say | Function |
|---|---|
| A choice or anchor displayed in the balloon | All displayed choices and anchors can be recognized. Recognizing one has the same effect as selecting it. The recognized words update automatically as choices appear and disappear. |
| “Menu Shell” | Change shell ⇒ proceed to “Selection” |
| “Menu Change ghost” | Change ghost ⇒ proceed to “Selection” |
| “Menu Call another ghost” | Call a ghost ⇒ proceed to “Selection” |
| “Menu Balloon” | Change balloon ⇒ proceed to “Selection” |
| “Cancel” | Cancel the request and return to “Conversation partner” |
| Another conversation partner's name | Switch the conversation partner to that person. |

Say “Menu” and the item name together. The item names are those shown in the right-click menu, such as “Shell” and “Balloon,” and change to match SSP's display language.<br>
Say “Cancel” to cancel the request and return to the conversation partner stage. To switch conversation partners, you can also call the other person's name directly without saying “Cancel.”

The ghost receives the words of a choice as `OnVoiceRecognitionWord`. If the ghost responds to this event, its response takes priority. If it does not respond, the choice is selected.<br>
If the words of a choice are the same as “Cancel,” the choice takes priority.

### Selection

This stage appears when there are further choices, such as after selecting “Menu Shell.”<br>
Say the choice displayed in the list or one of the special commands below. Conversation partner names are not recognized at this stage. To switch partners, first say “Cancel” to go back.

- The list displays up to 10 items per page, with numbered icons from 1 to 10. Longer lists are divided into pages.
- The “Change ghost” and “Call another ghost” lists include installed ghosts, not just those currently running. You can select a ghost by its name or by the name of its main character or sub-character.
- The “Shell” list contains the shells for the conversation partner's ghost. The “Balloon” list contains installed balloons.
- After a selection, the palette returns to the conversation partner stage for “Change ghost,” or to the “Request” stage for other selections.

| What to say | Function |
|---|---|
| A number (in Japanese) | Say the number shown in the icon at the start of a choice to select that item. |
| “Next” (tsugi e) or “Previous” (mae e) | Turn the page of choices. “Next” appears in the list only when there is a next page, and “Previous” only when there is a previous page. |
| “Forward” (saki e) or “Back” (modoru) | Turn 10 pages of choices at once. “Forward” appears in the list only when there are pages beyond the page 10 pages ahead, and “Back” only when you are on page 11 or later. |
| “Cancel” | Cancel the selection and return to “Request” |

“Next” (tsugi e), “Previous” (mae e), “Forward” (saki e), and “Back” (modoru) are spoken in Japanese regardless of SSP's display language. “Cancel” is spoken in the display language.

## If recognition is not working well

- Check whether the volume meter moves. If it does not, the microphone may not be selected or may be muted. Check “Audio input source” and the microphone volume in Windows sound settings.
- Recognition works better if you speak clearly and in one breath in a quiet place. Say long names without breaking them up.
- If training is available to help the recognition engine learn your voice, run it from “[Speech recognition/Voice synthesis](../config/dictation.md)” in Preferences to improve recognition.
- Make sure you are calling the correct name. Only the names of running ghosts are recognized.
- If words are not recognized after choices appear, the palette may still be updating and unable to listen immediately after the choices are displayed. Wait a moment and try again.
