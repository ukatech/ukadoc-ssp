# SSP messenger

SSP messenger lets you exchange messages with SSP users and [IP Messenger](http://ipmsg.org/) users on the same network.<br>
It uses the same communication protocol as IP Messenger, so you can use it even if the other person does not use SSP. If they also use SSP, you can send Sakura Script as a message and have their ghost speak it.

You can send the following:

- Text messages (you can also send Sakura Script if the recipient uses SSP)
- Attached files and folders
- Images pasted into the message body (inline images)

If the recipient supports encryption, messages are automatically encrypted before sending.

To use it, simply [add a recipient](addto.md) if necessary and [send a message](sendto.md).<br>
People on the same network appear in the user list without needing to be registered.

## Before you begin

SSP messenger is not available by default. Turn on "Use IP Messenger compatibility mode" under "[IM](../../config/im.md)" in Preferences.<br>
While it is off, you cannot select "SSP messenger" under "Functions" in the right-click menu.

!!! tip "ヒント"

    Communication uses UDP and TCP on the port specified under "IM" in Preferences (the default is 2425).<br>
    If a firewall blocks communication, other users may not appear in the list or attachments may not be received.<br>
    SSP messenger is unavailable when SSP is started in read-only mode (`--option readonly`), regardless of this setting.

## How to open

Select "[Functions](../index.md#sspメッセンジャ)→SSP messenger" from the right-click menu. The shortcut is **Ctrl - M**.<br>
Close it with the ESC key or "File→Close". The window size and the widths of the sections described below are retained for the next session.

## Screen layout

![SSP messenger screen layout (schematic)](../../assets/screenshots/functions/sspim/window.svg)

The diagram above illustrates the screen layout; some details differ from the actual screen.

- **1. User list**<br>
  Users are listed by group. Users without a group appear under "(Default)". Icons vary depending on whether the user is using SSP and whether they are away.<br>
  Users shown in gray are currently unavailable, but their logs remain.<br>
  **Double-click** a user to open a tab, or **right-click** to display the same menu as the "Register" menu. Drag the vertical divider between the list and the message area to change the list's width. **Double-click** the divider to collapse or restore the list.
- **2. Tabs**<br>
  These are tabs for users whose conversations are open. Close a tab using the × at its right edge or by **middle-clicking** it. The log remains after a tab is closed, and the tab reopens when a message arrives from that user.<br>
  You can **drag** tabs to reorder them. Open tabs and their order are retained the next time SSP starts.
- **3. Log list**<br>
  Messages exchanged with the selected user are listed with the newest at the top. From left to right, the columns are time, ghost, and script. The icon at the beginning shows whether a message was received or sent, whether it is sent, sending, failed, or queued, and whether it is encrypted.<br>
  Click a row to [view](sendto.md#過去のログを見る) its contents.
- **4. Message area**<br>
  Write your message here. If there are attachments, they appear in a list on the right.
- **5. Buttons**<br>
  "Clear" removes the message and attachments. "Preview" lets you check the message by having your own ghost speak it. "Send" sends it to the selected user.
- **6. Left side of the status bar (format)**<br>
  Shows whether the message format is "Text" or "SakuraScript". Click to switch between them.
- **7. Center and right side of the status bar**<br>
  The center shows the message size (number of bytes in UTF-8), or "Viewer" while viewing past logs. The right side shows the number of users in the user list.
- **8. Menu**<br>
  The menus are "File", "Edit", and "Register". "Edit" provides cut, copy, paste, and delete commands for the message area. "Register" provides commands for adding, editing, and deleting recipients, as described on the [Add a recipient](addto.md) page.

## When you receive a message

When a message arrives, the ghost speaks its contents.<br>
If the sender specified a ghost and that ghost is running, it speaks the message; otherwise, the currently displayed ghost does. The sender is displayed in the balloon in the same way as when receiving SSTP.<br>
If "Do not translate when using SSTP" under "IM" in Preferences is on, the received content is played without passing it through the ghost's translation. This is on by default.

At the same time, the message is added to that user's tab and log. Up to the latest 100 entries are kept per user, and they remain even after SSP closes.

- **Attachments**<br>
  These are saved to the **desktop** without confirmation. If a file with the same name exists, a number is appended to the name. The limits are 2GB per item, 4GB per message, and 256 items per message. Anything exceeding these limits is not received.
- **Images in the message**<br>
  Up to 10 images per message are received, each up to 10MB. Images in messages received as text are also displayed in the balloon.
- **Sealed letters**<br>
  These are displayed immediately without asking for confirmation to open them. The sender is notified that the letter was opened.

For instructions on opening received files, see "[View past logs](sendto.md#過去のログを見る)".
