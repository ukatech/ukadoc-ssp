# Calendar

This feature lets you register events and anniversaries and have a ghost read them aloud. You can manage events by date, just as in a typical scheduling application.<br>
Open it from the right-click menu under “[Features](../index.md#カレンダー)→Calendar”. The shortcut key is **Ctrl - D**.

## Basic operations

- **Select a date**<br>
  **Click** a date to select it. You can also use the **arrow keys**.
- **Edit events**<br>
  **Double-click** the selected date or press **Enter** to open [Schedule editing](schedule.md) for that day.
- **Move between months**<br>
  Use the **PageUp** and **PageDown** keys or the mouse **wheel** to move to the previous or next month. Hold down **Ctrl** to move 12 months at a time. Depending on the skin, you can also click the previous or next month area to move between months.
- **Select a year or month**<br>
  **Click** the year or month on the calendar to display a list. You can select a year within 5 years before or after the selected year (from 1970 to 2094), or a month from January to December.
- **Open the menu**<br>
  **Right-click** the calendar to open the [menu](menu.md).
- **Move and close**<br>
  You can **drag** the calendar to move it. It snaps to the edge when moved close to the edge of the screen. Its position is retained the next time you start it. Press **Esc** to close it.

Sundays and public holidays use the appearance defined for holidays by the skin. Saturdays use the appearance defined for Saturdays, if the skin provides one.<br>
Public holidays are loaded from the holiday list (`holidays.txt`) in the language folder. If a holiday list such as `holidays-JP.txt` exists for the country in your computer's regional settings, it takes priority.

## Event types

Events displayed in the calendar come from 3 sources.

- **Your events**<br>
  These are events registered through [Schedule editing](schedule.md). They are saved as an iCalendar file at `data\schedule\schedule.ics` in the SSP folder.
- **Ghost-registered events**<br>
  These are events registered by ghosts using `\![execute,schedule-add]`. They are saved separately from your events at `data\schedule\ghost\schedule.ics` and shared by all ghosts. You can view them in the calendar, but you cannot edit them. To delete them all at once, use “[Delete all](menu.md#すべて削除)→Ghost-registered events” in the menu.
- **Schedule sensor events**<br>
  These are events retrieved from the Internet. You can view them in the calendar, but you cannot edit them. See “Schedule sensor” below for details.

## Having a ghost read events aloud

A ghost reads events aloud at the following times. Events are not read aloud when no ghost is running.

- **From the menu**<br>
  Select “Read events” to hear the list of events for the selected day, or “Today's events” to hear today's list.
- **When an event is about to start**<br>
  The default is 5 minutes before the start. If an event specifies a notification time (as with events registered by a Schedule sensor or a ghost), that time is used instead. Events without a specified time are announced at around 23:55 on the previous day (when the notification time is 5 minutes).<br>
  This applies to events today and tomorrow.
- **When you hover over a mark below a date**<br>
  Hold the pointer still over a mark indicating an event type for about 1 second to have the event read aloud. Both past and upcoming events are read aloud.

That alone would be no different from an ordinary scheduler, but a ghost that supports calendar events will react according to the event type. For example, it might look anxious if the type is “Deadline”.<br>
If the ghost does not support this, SSP reads the event aloud instead. When you hover over a mark, the event's Sakura Script is used. If there is no Sakura Script, the title and details are used. When an event is about to start, the title and details are followed by the Sakura Script, if present.

!!! tip "ヒント"

    Even if a notification sound is specified for an event, it will not play when the ghost handles the event notification itself.

## Schedule sensor

A “Schedule sensor” is a component that retrieves events from an Internet calendar (in iCalendar format). UKADOC also calls it a “calendar plugin”. When you install a sensor, events from its source appear in the calendar.

- Select a sensor from “Schedule sensor” in the calendar menu to update it manually. A dialog may appear asking for permission to connect to the network.
- All installed sensors are also updated automatically shortly after startup and every 30 minutes thereafter. They are not updated automatically when SSP is started in read-only mode (`--option readonly`).
- Each retrieval completely replaces the previous events from that sensor. They are kept separate from your events and can be viewed in the calendar but not edited.
- Sakura Script included in events retrieved from a sensor is played as a script received from an external source.
- You can view installed sensors in Explorer under the “Schedule sensor” type.

See the documentation for each installed sensor for details of its specific features.<br>
The former schedule submission feature has been discontinued.

## Calendar skins

You can change the calendar's appearance by switching skins. Layouts vary greatly between skins, but the features remain the same. Switch skins from “Skin” in the menu, and view installed skins in Explorer under the “Calendar skin” type.<br>
You can change the size under “Scale” in the menu and the transparency under “[Display](../../config/disp.md)” in Preferences.

The specifications for calendar events and Sakura Script for ghost authors are available on [UKADOC](http://ssp.shillest.net/ukadoc/manual/index.html).
