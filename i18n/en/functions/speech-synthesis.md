# Voice synthesis

This feature reads aloud what a ghost says in its balloon.<br>
In addition to voices installed in Windows, you can use voices from external voice synthesis software such as VOICEVOX or from cloud voice synthesis services.<br>
You can assign a different voice to each character (`\0`, `\1`, `\2` and onward).

!!! tip "ヒント"

    This feature gives the ghost a voice. To speak to a ghost yourself, see [Speech recognition](speech-recognition.md).

## Getting started

1. Select “Features”→“Voice synthesis” from the right-click menu. The item is checked and reading aloud begins.<br>
   Select it again to turn it off. The on/off state is retained the next time SSP starts.
2. In [Speech recognition/synthesis](../config/dictation.md) under Preferences, select a voice for each character. If you leave the selection at “(System Default)”, the default Windows voice is used.
3. Adjust the speaking rate, volume, and pitch as needed. Changes take effect from the next utterance; you do not need to restart SSP.

An utterance already in progress when you turn the feature on will not be read aloud. Reading begins with the next script.<br>
When you turn it off, reading stops after the current and queued utterances are finished, or is cut off after approximately 10 seconds at most.

When the feature is turned on or off, the ghost receives `OnSpeechSynthesisStatus`.

## What is read aloud

Ordinary text in the balloon is read aloud as it appears.<br>
The following are not read aloud:

- Choices and anchors (text you click to select).
- Emoji and symbols such as “★”. Symbols within a sentence are skipped with a pause. Utterances containing only punctuation are not read aloud either.
- Characters displayed in a symbol font.
- Text displayed instantly without waits. Text inside a quick section (`\_q`) is also not read aloud.
- Text that the ghost has specified should not be read aloud, or should be replaced with different text for speech, using `\__v[disable]` or `\__v[alternate,文字列]`. Some ghosts may read aloud words that differ from the balloon text.

Consecutive text from the same character is read together as a single utterance, while long text is divided into parts.<br>
When a new script starts, any unread text from the previous script is skipped, any speech in progress stops, and reading continues with the new utterance. When multiple ghosts speak at once, their scripts are read aloud in order.

The voice used depends on which character is speaking. The configured voices are used for the main character (`\0`), the sub-character (`\1`), and other characters (`\2` onward), respectively.<br>
The default pitch is 0 for the main character (`\0`), +5 (slightly higher) for the sub-character (`\1`), and -5 (slightly lower) for `\2` onward. This gives each character a slightly different pitch. You can change these settings at any time in [Speech recognition/synthesis](../config/dictation.md) under Preferences.

## Matching speech and text (synchronization)

This section explains the “Wait for script playback to match voice synthesis progress” option in Preferences.

- **Off (default)**<br>
  Balloon text progresses at its usual speed. The voice follows along as it reads.<br>
  If voice synthesis takes time on your system, the text will advance ahead of the voice. If the next script starts while the voice is behind, unread text from the previous utterance may be skipped.
- **On**<br>
  The ghost's script playback waits for the voice to catch up. This reduces the gap between balloon text and speech and makes skipped text less likely.<br>
  In return, if voice synthesis takes time, the ghost's movements will also slow down accordingly.

## Using external voice synthesis software

In addition to voices installed in Windows, the “Voice selection” list contains entries named “LocalAPI-0–9” and “CloudAPI-0–9”.<br>
These are slots for using external voice synthesis. Configure one set of server, voice, style, and other settings for each slot. You can assign different slots to each character or share the same slot.

- **LocalAPI**<br>
  Connects to software running on your computer or another computer on your network. VOICEVOX, VOICEVOX Nemo, SHAREVOX, AivisSpeech, COEIROINK v2, Style-BERT-VITS2, and OpenAI-compatible local servers are supported.
- **CloudAPI**<br>
  Connects to an online service. Aivis Cloud API and OpenAI TTS (or compatible services) are supported. You need an API key, and usage charges are subject to the service provider's terms.

To configure an external voice, follow these steps:

1. For LocalAPI, start the voice synthesis software first.
2. Open [Speech recognition/synthesis](../config/dictation.md) in Preferences, and select an entry such as “LocalAPI-0” under the character's “Voice selection”.
3. Click “Settings...” to its right, and select the software you want to use under “Type”.
4. Click “Browse...” to display a list of voices registered with the software, then select the voice you want to use. If you know the ID, you can enter it directly instead.
5. Click “OK” to close the dialog, then turn on “Features”→“Voice synthesis”.

How you fill in each field depends on the software. For details, see [Voice synthesis advanced settings dialog](../config/dictation.md#音声合成の詳細設定ダイアログ-右側の設定ボタン).

### Differences by type

If you leave the host name and port number blank, the following default destinations are used. The default host name for all LocalAPI types is your own computer (127.0.0.1).

| Type | Default destination | Volume | Pitch |
|---|---|---|---|
| VOICEVOX | Port 50021 | Applied | Applied |
| VOICEVOX Nemo | Port 50121 | Applied | Applied |
| SHAREVOX | Port 50025 | Applied | Applied |
| AivisSpeech | Port 10101 | Applied | Applied |
| COEIROINK v2 | Port 50032 | Applied | Applied |
| Style-BERT-VITS2 | Port 5000 | Not applied | Not applied |
| OpenAI TTS - Local | No dedicated default; uses port 50021 | Not applied | Not applied |
| Aivis Cloud API | api.aivis-project.com (port 443) | Applied | Applied |
| OpenAI TTS - Cloud | api.openai.com (port 443) | Not applied | Not applied |

- “OpenAI TTS - Local” does not have separate default ports for different software, so enter the port number for the server you are using.
- For types marked “Not applied”, changing the volume and pitch in Preferences does not affect the voice. The speaking rate is sent to all types.
- With Aivis Cloud API, synthesis may be slower if the pitch is anything other than 0.
- For the COEIROINK v2 style ID, specify a number from 0 to 31. Non-numeric input is treated as 0.
- For OpenAI TTS, `gpt-4o-mini-tts` is used if the voice ID (model name) is blank, and `coral` is used if the style ID (voice name) is blank.

External voices are played as they are synthesized, without waiting for the entire utterance to be ready. The playback device is the one selected under “Audio output device” in Preferences.

## If there is no voice

- Check that “Features”→“Voice synthesis” is checked.
- Check the “Audio output device” and volume in Preferences, as well as the Windows sound settings, to make sure sound can be played.
- For external voice synthesis software, check that the software is running and that the host name and port number are correct. If the voice list does not appear when you click “Browse...” and a buzzer sounds, SSP cannot connect to the software.
- For cloud services, check that the API key is entered correctly.
- If synthesis fails, an entry beginning with `[TTS]` is added to the error log.
- If there is a delay before you hear a voice, synthesis is taking time. Turn “Synchronization” on to match the ghost's movements to the voice, or off to prioritize movement.
- If voice synthesis is unavailable on your computer, its options in Preferences are grayed out and cannot be selected.
