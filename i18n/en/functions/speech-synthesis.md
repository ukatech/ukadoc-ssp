# Voice synthesis

This feature reads aloud exactly what a ghost says in its balloon.<br>
In addition to voices installed in Windows, you can use voices from external voice synthesis software such as VOICEVOX or from cloud voice synthesis services.<br>
You can assign a different voice to each character (`\0`, `\1`, `\2` and beyond).

!!! tip "ヒント"

    This feature gives the ghost a voice. To speak to the ghost yourself, see the [Speech recognition](speech-recognition.md) page.

## Getting started

1. Select Utilities→Voice synthesis from the right-click menu. A check mark appears next to the item, and reading aloud begins.<br>
   Select it again to turn it off. The on/off state is retained the next time you start SSP.
2. In Preferences, select a voice for each character under [Speech recognition/synthesis](../config/dictation.md). If you leave it at "(System Default)", the default Windows voice is used.
3. Adjust the speaking speed, volume, and pitch as needed. Changes take effect with the next utterance; you do not need to restart SSP.

An utterance already in progress when you turn the feature on will not be read aloud. Reading begins with the next script.<br>
When you turn it off, reading stops after the current and queued utterances have been read, but is cut off after about 10 seconds at most.

When the feature is turned on or off, the ghost receives `OnSpeechSynthesisStatus`.

## What is read aloud

Normal text displayed in the balloon is read aloud as it appears.<br>
The following are not read aloud:

- Choices and anchors (text you click to select).
- Emoji and symbols such as "★". Those in the middle of a sentence are skipped with a pause. Utterances consisting only of punctuation are not read aloud either.
- Characters displayed in a symbol font.
- Text displayed instantly without a wait. Text inside a quick section (`\_q`) is likewise not read aloud.
- Text that the ghost specifies not to read aloud, or to read using different text, with `\__v[disable]` or `\__v[alternate,文字列]`. Some ghosts may read aloud different words from those displayed in the balloon.

Consecutive text from the same character is read together in one utterance, while long passages are split partway through.<br>
When a new script starts, any unread text from the previous script is skipped, the current voice stops, and reading begins with the new utterance. When multiple ghosts speak at the same time, their scripts are read aloud in sequence.

The voice used depends on which character is speaking. The configured voice is used for each of the main character (`\0`), the secondary character (`\1`), and the other characters (`\2` onward).<br>
The default pitch is 0 for the main character (`\0`), +5 (slightly higher) for the secondary character (`\1`), and -5 (slightly lower) for `\2` onward. This gives each character a slightly different pitch. You can change it at any time under [Speech recognition/synthesis](../config/dictation.md) in Preferences.

## Synchronizing voice and text

This section explains the "Wait for script playback to match the progress of voice synthesis" option in Preferences.

- **Off (default)**<br>
  The balloon text advances at its usual speed. The voice follows along behind it.<br>
  If voice synthesis takes time, the text advances ahead of the voice. If the next script starts while the voice is behind, unread portions of the previous utterance may be skipped.
- **On**<br>
  Playback of the ghost's script waits for the voice to catch up. This reduces the gap between the balloon text and the voice and makes skipped text less likely.<br>
  In return, if voice synthesis takes time, the ghost's actions will also slow down accordingly.

## Using external voice synthesis software

The "Voice selection" list includes "LocalAPI-0–9" and "CloudAPI-0–9" entries in addition to the voices installed in Windows.<br>
These are slots for using external voice synthesis. Configure one set of server, voice, style, and other settings per slot. You can assign a different slot to each character or share the same slot.

- **LocalAPI**<br>
  Connects to software running on your computer or another computer on your network. VOICEVOX, VOICEVOX Nemo, SHAREVOX, AivisSpeech, COEIROINK v2, Style-BERT-VITS2, and OpenAI-compatible local servers are supported.
- **CloudAPI**<br>
  Connects to an internet service. Aivis Cloud API and OpenAI TTS (or compatible services) are supported. You need to obtain an API key, and usage fees are subject to the service's terms.

Follow these steps to configure it:

1. For LocalAPI, start the voice synthesis software first.
2. Open [Speech recognition/synthesis](../config/dictation.md) in Preferences and select an entry such as "LocalAPI-0" under the character's "Voice selection".
3. Press "Settings..." to its right and select the software under "Type".
4. Press "Browse..." to display a list of voices registered in the software, then select the voice you want to use. If you know the ID, you can enter it directly.
5. Close with "OK" and turn on Utilities→Voice synthesis.

The settings differ depending on the software. For details, see [Voice synthesis advanced settings dialog](../config/dictation.md#音声合成の詳細設定ダイアログ-右側の設定ボタン).

### Differences by type

If the host name and port number are left blank, the following default connection destinations are used. The default host name for all LocalAPI types is your own computer (127.0.0.1).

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

- "OpenAI TTS - Local" does not use a different port for each software package, so enter the port number for the server you are using.
- For types marked "Not applied", changing the volume and pitch in Preferences does not change the voice. How speaking speed is applied depends on the software or service.
- With Aivis Cloud API, synthesis may be slower when the pitch is anything other than 0.
- For the COEIROINK v2 style ID, specify a number from 0 to 31. Non-numeric input is treated as 0.
- For OpenAI TTS, `gpt-4o-mini-tts` is used if the voice ID (model name) is blank, and `coral` is used if the style ID (voice name) is blank.

External voices are played as they are synthesized, without waiting for the entire utterance to be ready. Playback uses the device selected under "Audio output" in Preferences.

## If you cannot hear a voice

- Check that Utilities→Voice synthesis is checked.
- Check "Audio output" and the volume in Preferences, as well as the Windows sound settings, to make sure sound can be heard.
- For external voice synthesis software, check that the software is running and that the host name and port number are correct. If pressing "Browse..." does not display a list of voices and a buzzer sounds, SSP cannot connect to the software.
- For cloud services, check that the API key is entered correctly.
- If synthesis with a Windows voice fails, an entry beginning with `[TTS]` is written to the error log. Failures to connect to external voice synthesis software or the cloud are not recorded in the error log.
- If there is a delay before the voice starts, synthesis is taking time. Turn "Synchronization" on to match the ghost's actions, or off to prioritize its actions.
- If voice synthesis is unavailable on your computer, the voice synthesis options in Preferences are grayed out and cannot be selected.
