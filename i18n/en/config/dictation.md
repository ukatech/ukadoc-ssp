# Preferences: Speech recognition/synthesis

This page explains the Speech recognition/synthesis page in the dialog opened by selecting Preferences from the Settings submenu of the right-click menu.

Use this page to configure SSP's speech recognition and synthesis features.

For instructions on using these features, see the [Speech recognition](../functions/speech-recognition.md) and [Voice synthesis](../functions/speech-synthesis.md) pages.

!!! tip "ヒント"

    If speech recognition or voice synthesis is unavailable on your computer, the options in the corresponding group are grayed out and cannot be selected.<br>
    For each option, "(System Default)" means that the selection in Windows settings is used. You can normally leave this unchanged.

## Options

### Speech recognition

Select Features→Speech recognition to open and use the recognition palette.

!!! tip "ヒント"

    Changes to these settings take effect immediately in any open recognition palette. You do not need to restart SSP.

- **Recognition engine**<br>
  Select the speech recognition engine. (System Default) uses the engine selected in the Speech Recognition Control Panel.<br>
  If your computer has multiple recognition engines, select one that matches the language you speak.
- **Profile**<br>
  Select the training data used to improve recognition accuracy. (System Default) uses the profile selected in the Speech Recognition Control Panel.<br>
  Change this when you want to use different training results for different users.
- **Recognition engine settings, microphone settings, and training**<br>
  These options may be available depending on the recognition engine. Normally, all are disabled.<br>
  When enabled, clicking one opens the corresponding settings screen provided by the recognition engine. Use "Microphone settings" to adjust the microphone volume, and "Training" to teach the engine your speech patterns and improve recognition accuracy.
- **Audio input source**<br>
  Select an audio input source, such as a microphone jack or headset. (System Default) uses the source selected in the Speech Recognition Control Panel.<br>
  The "Settings..." button on the right is available only if the selected input source has its own settings screen.

### Voice synthesis

Turn on Features→Voice synthesis to use this feature.

!!! tip "ヒント"

    Changes to these settings take effect the next time text is read aloud. You do not need to restart SSP.

- **`\0` (main character)**<br>
  Configure the voice for the main character (`\0`). You can select a voice, adjust its pitch, and use the settings button to configure advanced settings.
- **`\1` (secondary character)**<br>
  Configure the voice for the secondary character (`\1`). You can select a voice (it can be the same as `\0` or `\2`), adjust its pitch, and use the settings button to configure advanced settings.
- **`\2` and later (other characters)**<br>
  Configure the voice for additional characters from `\2` onward. You can select a voice (it can be the same as `\0` or `\1`), adjust its pitch, and use the settings button to configure advanced settings.
- **Voice selection**<br>
  The list includes voices installed in Windows and the "LocalAPI-0–9" and "CloudAPI-0–9" slots for using external voice synthesis.<br>
  After selecting a "LocalAPI-" or "CloudAPI-" slot, use "Settings..." on the right to configure the connection and other settings before use.<br>
  For Windows voices, "Settings..." is available only if the selected voice has its own settings screen.
- **Pitch**<br>
  The height of the voice. You can select a value from -10 to 10 (0 is the baseline). Higher values produce a higher voice.<br>
  The defaults are 0 for `\0`, +5 (slightly higher) for `\1`, and -5 (slightly lower) for `\2` onward.<br>
  Pitch has no effect with Style-BERT-VITS2 or OpenAI TTS.
- **Audio output destination**<br>
  Select an output destination for audio, such as speakers or a headphone jack. Use the settings button to configure advanced settings.
- **Speaking rate**<br>
  Adjust the reading speed for voice synthesis. Use the slider to set it from "Slow" to "Fast". Adjust it from the standard position.<br>
  This setting applies to all characters.
- **Volume**<br>
  Adjust the volume level for voice synthesis. Use the slider to set it from 0% to 100%. The default is 100%.<br>
  This setting applies to all characters. Volume has no effect with Style-BERT-VITS2 or OpenAI TTS.
- **Wait for script playback to match voice synthesis progress**<br>
  Synchronize the timing of the script display with the voice synthesis reading speed.<br>
  When off, the text in the balloon advances at its normal speed, and the voice follows it. When on, ghost playback waits for the voice to catch up, reducing the gap between the voice and text (but ghost movement will also slow down if synthesis takes time). This is off by default.

## Voice synthesis advanced settings dialog (settings button on the right)

Click "Settings..." for a "LocalAPI-" or "CloudAPI-" slot to open this dialog. Select the type of software or service to use and enter the required information.<br>
All fields are optional except the API key when using cloud voice synthesis. Enter only what you need and leave the rest blank. Fields not used by the selected type are grayed out and cannot be edited.

- **Type**<br>
  Select the voice synthesis software or service to use. LocalAPI slots offer local software, while CloudAPI slots offer cloud services.
- **Voice ID / Style ID / Browse...**<br>
  Specify the voice to use. Click "Browse..." to retrieve a list of voices from the connected software and select one by name. You can also enter the ID directly if you know it.<br>
  For LocalAPI, "Browse..." will not display a list if the connected software is not running (a buzzer will sound). Start the software before clicking it.<br>
  For Aivis Cloud API and OpenAI TTS, "Browse..." opens a web page with a list of voices in your browser instead of retrieving a list.
- **Host name / IP and port number**<br>
  For LocalAPI, specify the computer running the software to connect to. You can leave this blank if it is running on the same computer.
- **API key**<br>
  This is the key used to connect to a cloud service. Obtain it from the service's management screen and paste it here.

### LocalAPI

- **VOICEVOX,VOICEVOX Nemo,SHAREVOX,AivisSpeech**<br>
  Use the Browse button to select a voice ID by character name. You can also enter the ID directly if you know it.<br>
  You can leave the host name and port number blank if the software is running on the same PC.
- **COEIROINK v2**<br>
  Use the Browse button to select a voice ID and style ID by character name. You can also enter the IDs directly if you know them.<br>
  Enter a number from 0 to 31 for the style ID. Non-numeric input is treated as 0.<br>
  You can leave the host name and port number blank if the software is running on the same PC.
- **Style-BERT-VITS2**<br>
  Use the Browse button to select a voice ID and style ID by character name. You can also enter the IDs directly if you know them.<br>
  Enter a style name for the style ID. If you know the ID, you can enter it instead.<br>
  You can leave the host name and port number blank if the software is running on the same PC.<br>
  Start Server.bat (`server_fastapi.py`).
- **OpenAI TTS - Local (local API compatible)**<br>
  Enter the name of a Text-to-speech AI model for the voice ID, such as "irodori-tts".<br>
  Enter the style ID according to the compatible server's specifications. For example, for Irodori-TTS-Server, enter the filename of a reference voice wav file in the voices folder (without the extension).<br>
  You can leave the host name blank if the software is running on the same PC. The port number must be set for each service. For example, for Irodori-TTS-Server, it is 8088.

### CloudAPI

- **Aivis Cloud API**<br>
  Copy and enter the "Model UUID" for the voice ID. Note: this is not the speaker UUID.<br>
  The style ID is listed on the voice's details page.<br>
  A pitch of 0 is recommended. Other values may slow down synthesis.<br>
  You can obtain an API key from [this dashboard](https://hub.aivis-project.com/cloud-api/dashboard). Paste it into the key field.
- **OpenAI TTS - Cloud (cloud API or compatible service)**<br>
  Enter the name of a Text-to-speech AI model for the voice ID, such as "gpt-4o-mini-tts" or "tts-1".<br>
  For the style ID, enter a name listed in the ["Voice options" section of this documentation](https://developers.openai.com/api/docs/guides/text-to-speech#voice-options). Examples: "marin", "cedar"<br>
  You can obtain an API key from [this dashboard](https://platform.openai.com/account/api-keys). Paste it into the key field.<br>
  If you use a compatible service, set the host name. You can leave it blank when using OpenAI Text-to-speech.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
