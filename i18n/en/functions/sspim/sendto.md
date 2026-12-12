# SSP messenger: Sending messages

Select a recipient in the user list or by their tab, write a message in the message field, and press "Send".<br>
You can send to one recipient at a time: the person whose tab is displayed.

## Select a recipient

**Click** a person in the user list to switch to their tab if it is already open. If their tab is closed, **double-click** them to open it.<br>
If the person is not in the user list, [add the recipient](addto.md).

## Message format

There are two message formats: "Text" and "SakuraScript". The current format is shown at the far left of the status bar; **click** it to switch formats. Your selection is retained for future use.

- **Text**<br>
  Your message is delivered as plain text, and the recipient's ghost speaks it. You can use this even if the recipient is not using SSP.
- **SakuraScript**<br>
  The message is sent as Sakura Script, and the recipient's ghost plays the received script as is. Line breaks in the message field are replaced with `\n`.

You can select "SakuraScript" only when the recipient is confirmed to be using SSP. Otherwise, the far left of the status bar is grayed out, and messages are sent as "Text" even if "SakuraScript" is selected.

## Preview

Press the "Preview" button to have your ghost speak what you have written. This lets you check the script for errors before sending it.<br>
The balloon shows the sender as it would when the message is received, with "(local)" appended to the display that starts with "from" to indicate that it is a preview. For "Text", the message is converted into a form the ghost can speak before playback.<br>
You cannot preview a message if no ghost is running.

## Send

Press the "Send" button to send the message to the selected recipient. You can send only when the message has text or an attachment, a recipient is selected, and you are not viewing a past log entry. Sent messages are recorded in the log just like received messages.

- **Clear after sending**<br>
  In Preferences→[IM](../../config/im.md), turn on "Clear the message dialog after sending" to clear the message and attachments each time you send.
- **If a message is not delivered**<br>
  If the recipient does not acknowledge receipt, SSP sends the same content again. If there is no response after a maximum of 3 attempts, the log icon changes to a send error icon.
- **Encryption**<br>
  If the recipient supports encryption, the message is automatically encrypted before sending. The log icon shows whether it was encrypted. If the recipient's side is not ready for encryption, the message is sent unencrypted.

### When the recipient is unavailable

You can also send to grayed-out recipients (those who are currently unavailable). SSP holds the message instead of sending it immediately, then sends it automatically about 30 seconds after the recipient returns to the network.

While the message is held, the log icon indicates that it is pending. Held messages remain even if you quit SSP, and they are sent even if the messenger window is closed. Attachments are also held, but if an original file is gone before sending, that file will not be sent.

## Attach files

**Drag and drop** files or folders onto the messenger window. A list of attachments appears to the right of the message field. To remove an attachment, select it and press the **Del** key.<br>
You can send attachments without any message text.

!!! tip "ヒント"

    The recipient connects to your SSP to receive attachments. Sent files are shared only until you quit SSP. Do not quit SSP until the recipient has finished receiving them.

## Paste images into the message

You can insert an image into the message by pasting it into the message field or dropping an image file there. Press **Ctrl - V** to paste an image from the clipboard.

![Screen with attachments and an inline image (schematic)](../../assets/screenshots/functions/sspim/sendto/attach.svg)

- **1. Inline image**<br>
  Inserted within the message.
- **2. Attachment list**<br>
  Shows the names of attached files.
- **3. Format**<br>
  Select "Text" when sending images in the message.

- When you drop an image file, it is inserted at the drop position. PNG and JPEG files are inserted as is; other formats are converted to PNG.
- Files that are not images become attachments when dropped into the message field.
- You can include up to 10 images per message, each up to 10MB. Images exceeding these limits are sent as attachments.
- When the message format is "SakuraScript", all inline images are sent as attachments.

If the recipient is using SSP, inline images sent as "Text" also appear in the balloon.

## View past logs

![Screen showing a past log entry (schematic)](../../assets/screenshots/functions/sspim/sendto/view.svg)

**Click** a row in the log list to display its contents in the message field and attachment list. While viewing it, the message field is read-only and "Viewer" appears in the center of the status bar. You cannot press "Send" or drop files. You can press "Preview" to replay a script you received in the past.

- **1. Selected log entry**<br>
  The row you clicked.
- **2. Message field**<br>
  It is read-only.
- **3. Status bar**<br>
  Shows "Viewer" instead of the message size.
- **4. Attachment list**<br>
  Shows the names of files attached to the log entry.

To return to editing, click an empty area in the log list, press "Clear", or switch to another recipient's tab. The viewed content disappears from the message field.

- **Reply**<br>
  **Double-click** a log row to create a reply draft quoting its contents. Two blank lines are added at the beginning of the message, and each quoted line is prefixed with "> ". For "SakuraScript", the entire quote is enclosed in `\_q`.
- **Open received attachments**<br>
  **Double-click** a received file in the attachment list. Images and archives open in SSP's built-in viewers. Other files are selected in Explorer. Files are not executed.<br>
  Sent attachments cannot be opened because only their names are retained.
- **URLs in the message**<br>
  Click to open them in a browser.
- **Images in the message**<br>
  **Double-click** to open them in the Picture viewer.
- **Delete logs**<br>
  Select "Register→Clear logs" to delete the selected recipient's logs.
