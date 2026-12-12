# SSP messenger

SSP messenger lets you exchange messages with SSP users and [IP Messenger](http://ipmsg.org/) users on the same network.<br>
It uses the same protocol as IP Messenger, so the other person does not need to be using SSP. If they are using SSP, you can send Sakura Script as a message and have their ghost speak it.

You can send the following:

- Text messages (including Sakura Script if the recipient is using SSP)
- Attached files and folders
- Images pasted into the message body (inline images)

If the recipient supports encryption, messages are automatically encrypted before they are sent.

To use it, simply [add a recipient](addto.md) if necessary and [send a message](sendto.md).<br>
Users on the same network appear in the user list without needing to be registered.

## Before you begin

SSP messenger is not available by default. Turn on “Use IP Messenger compatible mode” under “[IM](../../config/im.md)” in Preferences.<br>
While it is off, you cannot select “SSP messenger” under “Features” in the right-click menu.

!!! tip "ヒント"

    Communication uses UDP and TCP on the port specified under “IM” in Preferences (2425 by default).<br>
    If a firewall blocks the port, other users may not appear in the list, or attachments may not be received.<br>
    SSP messenger is unavailable when SSP is started in read-only mode (`--option readonly`), regardless of this setting.

## Opening SSP messenger

Select “[Features](../index.md#sspメッセンジャー)→SSP messenger” from the right-click menu. The keyboard shortcut is **Ctrl - M**.<br>
Close it with the Esc key or “File→Close”. The window size and the widths of the sections described below are remembered for the next session.

## Understanding the window

![SSP messenger window layout (diagram)](../../assets/screenshots/functions/sspim/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. User list**<br>
  Users are listed by group. Users without a group appear under “(Default)”. The icons vary depending on whether the user is using SSP and whether they are away.<br>
  Users shown in gray are currently unavailable, but their logs remain.<br>
  **Double-click** a user to open a tab, or **right-click** to display the same menu as the “Register” menu. Drag the vertical boundary between the list and the message area to change the list width. **Double-click** the boundary to collapse or restore the list.
- **2. Tabs**<br>
  These are tabs for users with whom you have open conversations. Close a tab using the × at its right edge or by **middle-clicking** it. The log remains after a tab is closed, and the tab reopens when a message arrives from that user.<br>
  **Drag** tabs to reorder them. Open tabs and their order are remembered for the next session.
- **3. Log list**<br>
  Exchanges with the selected user are listed with the newest at the top. From left to right, the columns are time, ghost, and script. The icon at the beginning indicates whether the message was received or sent, whether it is sent, sending, failed, or pending, and whether it is encrypted.<br>
  Click a row to [view](sendto.md#過去のログを見る) its contents.
- **4. Message body**<br>
  Write your message here. If there are attachments, a list appears on the right.
- **5. Buttons**<br>
  “Clear” removes the message body and attachments. “Preview” lets you check what you wrote by having your own ghost speak it. “Send” sends it to the selected user.
- **6. Left side of the status bar (format)**<br>
  Shows whether the message body format is “Text” or “SakuraScript”. Click to switch between them.
- **7. Center and right side of the status bar**<br>
  The center shows the message body size (in UTF-8 bytes), or “Viewer” while viewing a past log. The right side shows the number of users in the user list.
- **8. Menus**<br>
  There are “File”, “Edit”, and “Register” menus. “Edit” provides cut, copy, paste, and delete commands for the message body. “Register” provides commands to add, edit, and delete recipients, as explained on the [Adding recipients](addto.md) page.

## When you receive a message

When a message arrives, a ghost speaks its contents.<br>
If the sender specified a ghost and that ghost is running, it speaks the message; otherwise, the currently displayed ghost speaks it. The sender is displayed in the balloon in the same format as when receiving SSTP.<br>
If “Do not translate when using SSTP” is on under “IM” in Preferences, received content is played without passing it through the ghost's translation process. This is on by default.

At the same time, the message is added to that user's tab and log. Up to the latest 100 entries are retained per user, even after SSP is closed.

- **Attachments**<br>
  These are saved to the **desktop** without confirmation. If a file with the same name exists, a number is appended to the name. The limits are 2GB per file, 4GB per message, and 256 files per message. Anything exceeding these limits is not received.
- **Images in the message body**<br>
  Up to 10 images per message are received, each no larger than 10MB. Images in message bodies received as text are also displayed in the balloon.
- **Sealed messages**<br>
  These are displayed immediately without asking for confirmation to open them. The sender is notified that the message was opened.

See “[Viewing past logs](sendto.md#過去のログを見る)” for how to open received files.
