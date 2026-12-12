# SSP messenger

SSP messenger lets you exchange messages with SSP users and [IP Messenger](http://ipmsg.org/) users on the same network.<br>
It uses the same communication protocol as IP Messenger, so you can use it even if the other person is not using SSP. If they are using SSP, you can send Sakura Script as a message and have their ghost speak it.

You can send the following:

- Text messages (including Sakura Script if the recipient is using SSP)
- Attached files and folders
- Images pasted into the message body (inline images)

Messages are automatically encrypted if the recipient supports encryption.

To get started, [add a recipient](addto.md) if necessary, then [send a message](sendto.md).<br>
People on the same network appear in the user list without being added.

## Before you start

SSP messenger is disabled by default. Turn on “Use IP Messenger compatible mode” under “[IM](../../config/im.md)” in Preferences.<br>
While it is off, you cannot select “SSP messenger” under “Utilities” in the right-click menu.

!!! tip "ヒント"

    Communication uses UDP and TCP on the port specified under “IM” in Preferences (2425 by default).<br>
    If a firewall blocks this port, other users may not appear in the list or attachments may not be received.<br>
    SSP messenger is unavailable when SSP is started in read-only mode (`--option readonly`), regardless of this setting.

## Opening SSP messenger

Select “[Utilities](../index.md#sspメッセンジャ)→SSP messenger” from the right-click menu. The shortcut key is **Ctrl - M**.<br>
Close it with the ESC key or “File→Close”. The window size and the widths of the sections described below are restored the next time you open it.

## Understanding the window

![SSP messenger window layout (diagram)](../../assets/screenshots/functions/sspim/window.svg)

The diagram above shows the window layout; some details differ from the actual window.

- **1. User list**<br>
  Users are listed by group. Users without a group are placed in “(Default)”. The icon changes depending on whether the user is using SSP and whether they are away.<br>
  Users shown in gray are currently unavailable, but their logs remain.<br>
  **Double-click** a user to open a tab, or **right-click** to open the same menu as the “Register” menu. Drag the vertical divider between the list and the message area to change the list's width. **Double-click** the divider to collapse or restore the list.
- **2. Tabs**<br>
  These are tabs for users with whom you have open conversations. Close a tab using the × at its right edge or by **middle-clicking** it. The log remains after you close the tab, and the tab reopens when a message arrives from that user.<br>
  You can **drag** tabs to rearrange them. The open tabs and their order are restored the next time you start SSP.
- **3. Log list**<br>
  Exchanges with the selected user appear here, with the newest at the top. The columns are, from left to right, time, ghost, and script. The icon at the beginning indicates whether the message was received or sent, whether it was sent, is being sent, encountered a sending error, or is waiting to be sent, and whether it is encrypted.<br>
  Click a row to [view](sendto.md#過去のログを見る) its contents.
- **4. Message body**<br>
  Write your message here. If there are attachments, they appear in a list on the right.
- **5. Buttons**<br>
  “Clear” removes the message body and attachments. “Check” lets you preview what you wrote by having your ghost speak it. “Send” sends it to the selected user.
- **6. Left end of the status bar (format)**<br>
  Shows whether the message body format is “Text” or “SakuraScript”. Click to switch between them.
- **7. Center and right end of the status bar**<br>
  The center shows the size of the message body (in UTF-8 bytes), or “Viewer” while you are viewing a past log. The right end shows the number of people in the user list.
- **8. Menus**<br>
  These are “File”, “Edit”, and “Register”. “Edit” provides cut, copy, paste, and delete actions for the message body. “Register” lets you add, edit, and delete recipients, as described on the [Adding recipients](addto.md) page.

## When you receive a message

When a message arrives, the ghost speaks its contents.<br>
If the sender specified a ghost and that ghost is running, it speaks; otherwise, the currently displayed ghost speaks. The sender is shown in the balloon in the same way as when receiving SSTP.<br>
If “Do not translate when using SSTP” under “IM” in Preferences is on, received content is played without passing it through the ghost's translation process. This is on by default.

The contents are also added to that user's tab and log. Up to the latest 100 entries are kept for each user, and they remain even after you exit SSP.

- **Attachments**<br>
  These are saved to the **desktop** without confirmation. If a file with the same name exists, a number is appended to the name. You can receive up to 256 items per message, with each item up to 2GB and a total of up to 4GB per message. Anything exceeding these limits is not received.
- **Images in the message body**<br>
  You can receive up to 10 images per message, each up to 10MB. Images in a message body received as text are also displayed in the balloon.
- **Sealed messages**<br>
  These are displayed immediately without asking you to confirm opening them. The sender is notified that the message was opened.

See “[Viewing past logs](sendto.md#過去のログを見る)” for how to open received files.
