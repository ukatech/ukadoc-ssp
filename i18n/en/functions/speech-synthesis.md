# Voice synthesis

This feature reads aloud what a ghost says in its balloon.<br>
In addition to the voices installed in Windows, you can use voices from external voice synthesis software such as VOICEVOX and from cloud voice synthesis services.<br>
You can assign a different voice to each character (`\0`, `\1`, `\2` and later).

!!! tip "ヒント"

    This feature gives the ghost a voice. To speak to the ghost using your own voice, see [Speech recognition](speech-recognition.md).

## Getting started

1. Select “Functions”→“Voice synthesis” from the right-click menu. A check mark appears next to the item, and speech begins.<br>
   Select it again to turn it off. The on/off state is retained the next time SSP starts.
2. Under [Speech recognition/synthesis](../config/dictation.md) in Preferences, select a voice for each character. If you leave it at “(System Default)”, the default Windows voice is used.
3. Adjust the speaking speed, volume, and voice pitch as needed. Changes take effect the next time speech begins; you do not need to restart SSP.

Any speech already in progress when you turn the feature on will not be read aloud. Speech begins with the next script.<br>
When you turn it off, it stops after finishing any speech currently playing or waiting in the queue, with a maximum wait of about 10 seconds.

When the feature is turned on or off, the ghost receives `OnSpeechSynthesisStatus`.

## What is read aloud

Normal text displayed in balloons is read aloud as it appears.<br>
The following are not read aloud.

- Choices and anchors (text you click to select).
- Emoji and symbols such as “★”. Symbols in the middle of a sentence are skipped with a pause. Speech containing only punctuation is not read aloud either.
- Characters displayed in a symbol font.
- Text displayed instantly without waits. Text in quick sections (`\_q`) is not read aloud either.
- Text that the ghost specifies should not be read aloud, or should be replaced with different text, using `\__v[disable]` or `\__v[alternate,文字列]`. Some ghosts may read aloud words that differ from the balloon text.

Consecutive text from the same character is read aloud together, while long passages are split into parts.<br>
When a new script begins, any unread text from the previous script is skipped, and any speech in progress stops so that the new speech can begin. When multiple ghosts speak at once, their scripts are read aloud in order.

The voice used depends on which character is speaking. The configured voices are used for the main character (`\0`), sub-character (`\1`), and other characters (`\2` onward), respectively.<br>
The default pitch is 0 for the main character (`\0`), +5 (slightly higher) for the sub-character (`\1`), and -5 (slightly lower) for `\2` onward. This gives each character a slightly different pitch. You can change these settings at any time under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

## Matching voice and text (synchronization)

This section explains the “Wait for script playback to match voice synthesis progress” option in Preferences.

- **Off (default)**<br>
  Balloon text progresses at its usual speed. The voice follows along as it reads the text aloud.<br>
  If voice synthesis takes time, the text moves ahead of the voice. If the next script starts while the voice is behind, unread text from the previous speech may be skipped.
- **On**<br>
  The ghost's script playback waits for the voice to catch up. This reduces the gap between balloon text and speech and makes skipped text less likely.<br>
  In return, if voice synthesis takes time, the ghost's movements will also slow down.

## Using external voice synthesis software

The “Voice selection” list includes “LocalAPI-0–9” and “CloudAPI-0–9” in addition to the voices installed in Windows.<br>
These are slots for using external voice synthesis. Configure one set of server, voice, style, and other settings per slot. You can assign different slots to each character or share the same slot.

- **LocalAPI**<br>
  Connects to software running on your computer or another computer on your network. Supports VOICEVOX, VOICEVOX Nemo, SHAREVOX, AivisSpeech, COEIROINK v2, Style-BERT-VITS2, and OpenAI-compatible local servers.
- **CloudAPI**<br>
  Connects to an online service. Supports Aivis Cloud API and OpenAI TTS (or compatible services). You need an API key, and usage fees are subject to the service's terms.

Configure them as follows:

1. For LocalAPI, start the voice synthesis software first.
2. Open [Speech recognition/synthesis](../config/dictation.md) in Preferences, and select an option such as “LocalAPI-0” under the character's “Voice selection”.
3. Click “Settings...” to its right, and select the software you want to use under “Type”.
4. Click “Browse...” to display a list of voices registered with the software, then select the voice you want to use. If you know the ID, you can enter it directly.
5. Click “OK” to close the dialog, then turn on “Functions”→“Voice synthesis”.

How you fill in each field depends on the software. For details, see the [Voice synthesis advanced settings dialog](../config/dictation.md#音声合成の詳細設定ダイアログ-右側の設定ボタン).

### Differences by type

If you leave the host name and port number blank, the following default connection destinations are used. For all LocalAPI types, the default host name is your own computer (127.0.0.1).

| Type | Default destination | Volume | Pitch |
|---|---|---|---|
| VOICEVOX | Port 50021 | Applied | Applied |
| VOICEVOX Nemo | Port 50121 | Applied | Applied |
| SHAREVOX | Port 50025 | Applied | Applied |
| AivisSpeech | Port 10101 | Applied | Applied |
| COEIROINK v2 | Port 50032 | Applied | Applied |
| Style-BERT-VITS2 | Port 5000 | Not applied | Not applied |
| OpenAI TTS - Local | No dedicated default; port 50021 is used | Not applied | Not applied |
| Aivis Cloud API | api.aivis-project.com (port 443) | Applied | Applied |
| OpenAI TTS - Cloud | api.openai.com (port 443) | Not applied | Not applied |

- “OpenAI TTS - Local” does not use a different default port for each application, so enter the port number for the server you use.
- For types marked “Not applied”, changing the volume and pitch in Preferences will not affect the voice. The effect of speaking speed varies by software or service.
- With Aivis Cloud API, synthesis may be slower when the pitch is anything other than 0.
- For the COEIROINK v2 style ID, specify a number from 0 to 31. Non-numeric input is treated as 0.
- For OpenAI TTS, `gpt-4o-mini-tts` is used if the voice ID (model name) is blank, and `coral` is used if the style ID (voice name) is blank.

External voices are played as they are synthesized, without waiting for the entire output to be ready. Playback uses the device selected under “Audio output” in Preferences.

## If you hear no voice

- Check that “Functions”→“Voice synthesis” is checked.
- Check “Audio output” and the volume in Preferences, as well as the Windows sound settings, to make sure sound can be played.
- For external voice synthesis software, check that the software is running and that the host name and port number are correct. If clicking “Browse...” does not display a list of voices and a buzzer sounds, SSP cannot connect to the software.
- For cloud services, check that the API key is entered correctly.
- If synthesis using a Windows voice fails, an entry beginning with `[TTS]` is recorded in the error log. Failures to connect to external voice synthesis software or the cloud are not recorded in the error log.
- If there is a delay before speech starts, synthesis is taking time. Turn “Synchronization” on to match the ghost's movements to the voice, or off to prioritize movement.
- If voice synthesis is unavailable on your computer, the Voice synthesis option in Preferences is grayed out and cannot be selected.
