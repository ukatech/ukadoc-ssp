# Settings: Speech recognition/synthesis

This page describes the "Speech recognition/synthesis" page in the dialog opened by selecting "Preferences" from the "Settings" submenu of the right-click menu.

On this page, you can configure SSP's speech recognition and synthesis features.

For instructions on using these features, see the [Speech recognition](../functions/speech-recognition.md) and [Voice synthesis](../functions/speech-synthesis.md) pages.

!!! tip "ヒント"

    If speech recognition or voice synthesis is unavailable on your computer, the options in the corresponding group are grayed out and cannot be selected.<br>
    "(System Default)" means that the option selected in Windows settings will be used. You can usually leave it as it is.

## Options

### Speech recognition

Select Utilities→Speech recognition to open and use the recognition palette.

!!! tip "ヒント"

    Changes to the settings in this section are immediately applied to the open recognition palette. You do not need to restart SSP.

- **Recognition engine**<br>
  Changes the speech recognition engine. (System Default) uses the engine selected in the Speech Recognition Control Panel.<br>
  If multiple recognition engines are installed on your computer, select one that supports the language you speak.
- **Profile**<br>
  Changes the training data used to improve recognition accuracy. (System Default) uses the profile selected in the Speech Recognition Control Panel.<br>
  Change this when you want to use different training results for different users.
- **Recognition engine settings, microphone settings, and training**<br>
  These options may be available depending on the recognition engine. They are normally all disabled.<br>
  When enabled, clicking one opens the settings screen provided by the recognition engine. "Microphone settings" lets you adjust the microphone volume, while "Training" helps the engine learn your speech patterns to improve recognition accuracy.
- **Audio input source**<br>
  Changes the audio input source, such as a microphone jack or headset. (System Default) uses the source selected in the Speech Recognition Control Panel.<br>
  The "Settings..." button on the right is available only if the selected input source has its own settings screen.

### Voice synthesis

Turn on Utilities→Voice synthesis to use this feature.

!!! tip "ヒント"

    Changes to the settings in this section take effect the next time speech is synthesized. You do not need to restart SSP.

- **`\0` (main character)**<br>
  Configures the voice for the main character (`\0`). You can select a voice, adjust its pitch, and use the settings button to access advanced settings.
- **`\1` (sub character)**<br>
  Configures the voice for the sub character (`\1`). You can select a voice (the same one as `\0` or `\2` is also allowed), adjust its pitch, and use the settings button to access advanced settings.
- **`\2` onward (other characters)**<br>
  Configures the voices for additional characters from `\2` onward. You can select a voice (the same one as `\0` or `\1` is also allowed), adjust its pitch, and use the settings button to access advanced settings.
- **Voice selection**<br>
  The list contains voices installed in Windows and the slots "LocalAPI-0–9" and "CloudAPI-0–9" for using external voice synthesis.<br>
  After selecting a "LocalAPI-" or "CloudAPI-" slot, use "Settings..." on the right to configure the connection and other details before use.<br>
  For Windows voices, "Settings..." is available only if the selected voice has its own settings screen.
- **Pitch**<br>
  Controls how high or low the voice sounds. You can choose a value from -10 to 10 (0 is the default). Higher values produce a higher voice.<br>
  The initial values are 0 for `\0`, +5 (slightly higher) for `\1`, and -5 (slightly lower) for `\2` onward.<br>
  Pitch has no effect on Style-BERT-VITS2 or OpenAI TTS.
- **Audio output destination**<br>
  Changes the audio output destination, such as speakers or a headphone jack. You can access advanced settings using the settings button.
- **Speaking rate**<br>
  Adjusts the speed of synthesized speech. Use the slider to choose a setting from "Slow" to "Fast". Adjust it from the standard position.<br>
  This setting applies to all characters.
- **Volume**<br>
  Adjusts the volume of synthesized speech. Use the slider to set it from 0% to 100%. The initial value is 100%.<br>
  This setting applies to all characters. Volume has no effect on Style-BERT-VITS2 or OpenAI TTS.
- **Wait for script playback to match the progress of voice synthesis**<br>
  Synchronizes the timing of script display with the speed of synthesized speech.<br>
  When off, text in the balloon advances at the usual speed, and the voice follows it. When on, ghost playback waits for the voice to catch up, reducing the gap between speech and text (but the ghost's movements will also slow down if synthesis takes time). This setting is off by default.

## Voice synthesis advanced settings dialog (settings button on the right)

This dialog opens when you click "Settings..." for a "LocalAPI-" or "CloudAPI-" slot. Select the type of software or service you want to use and enter the necessary information.<br>
All fields are optional except for the API key when using cloud voice synthesis. Fill in only what you need and leave the rest blank. Fields not used by the selected type are grayed out and cannot be edited.

- **Type**<br>
  Select the voice synthesis software or service to use. LocalAPI slots offer local software, while CloudAPI slots offer cloud services.
- **Voice ID / Style ID / Browse...**<br>
  Specify the voice to use. Click "Browse..." to retrieve a list of voices from the connected software and select one by name. You can also enter the ID directly if you know it.<br>
  For LocalAPI, "Browse..." will not display a list if the connected software is not running (a buzzer will sound). Start the software before clicking it.<br>
  For Aivis Cloud API and OpenAI TTS, "Browse..." opens a web page listing the voices in your browser instead of retrieving the list.
- **Host name / IP and port number**<br>
  For LocalAPI, specify the computer running the software to connect to. You can leave these fields blank if it is running on the same computer.
- **API key**<br>
  The key used to connect to a cloud service. Obtain it from the service's management page and paste it here.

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
  Enter a style name for the style ID. If you know the ID, you can enter that instead.<br>
  You can leave the host name and port number blank if the software is running on the same PC.<br>
  Start Server.bat (`server_fastapi.py`).
- **OpenAI TTS - Local (local API compatible)**<br>
  Enter the name of the text-to-speech AI model as the voice ID, such as "irodori-tts".<br>
  Enter the style ID according to the compatible server's specifications. For example, for Irodori-TTS-Server, enter the file name of the reference audio WAV file in the voices folder (without the extension).<br>
  You can leave the host name blank if the software is running on the same PC. The port number must be set for each service. For example, it is 8088 for Irodori-TTS-Server.

### CloudAPI

- **Aivis Cloud API**<br>
  Copy and enter the "model UUID" as the voice ID. Note: This is not the speaker UUID.<br>
  The style ID is listed on the voice's details page.<br>
  A pitch of 0 is recommended. Other values reportedly slow down synthesis.<br>
  You can obtain an API key from [this dashboard](https://hub.aivis-project.com/cloud-api/dashboard). Paste it into the key field.
- **OpenAI TTS - Cloud (cloud API or compatible service)**<br>
  Enter the name of the text-to-speech AI model as the voice ID, such as "gpt-4o-mini-tts" or "tts-1".<br>
  For the style ID, enter a name listed in the ["Voice options" section of this documentation](https://developers.openai.com/api/docs/guides/text-to-speech#voice-options). Examples: "marin", "cedar"<br>
  You can obtain an API key from [this dashboard](https://platform.openai.com/account/api-keys). Paste it into the key field.<br>
  If you use a compatible service, set the host name. You can leave it blank when using OpenAI text-to-speech.

## Buttons at the bottom

- **Help**<br>
  Opens help for the current page of the Preferences dialog (that is, this page).<br>
  The "?" mark in the upper-right corner of the dialog does the same.
- **Close**<br>
  Closes the Preferences dialog.<br>
  The "×" mark in the upper-right corner of the dialog does the same.
