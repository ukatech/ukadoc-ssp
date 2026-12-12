# Calendar

The Calendar lets you register appointments and anniversaries and have a ghost read them aloud. You can manage events by date, much like in a typical scheduling application.<br>
Open it from the right-click menu under “[Utilities](../index.md#カレンダー)→Calendar”. The shortcut is **Ctrl - D**.

## Basic operations

- **Select a date**<br>
  **Click** a date to select it. You can also use the **arrow keys**.
- **Edit events**<br>
  **Double-click** the selected date or press **Enter** to open [Schedule editing](schedule.md) for that day.
- **Move between months**<br>
  Use **PageUp** and **PageDown** or the mouse **wheel** to move to the previous or next month. Hold **Ctrl** to move 12 months at a time. Depending on the skin, you may also be able to click the previous or next month area.
- **Choose a year or month**<br>
  **Click** the year or month in the Calendar to open a list. You can select a year within 5 years of the selected year (from 1970 to 2094), or a month from January to December.
- **Open the menu**<br>
  **Right-click** the Calendar to open its [menu](menu.md).
- **Move and close**<br>
  You can **drag** the Calendar to move it. It snaps to the edge of the screen when brought close to it. Its position is remembered the next time you start it. Press **Esc** to close it.

Sundays and public holidays use the holiday appearance defined by the skin. Saturdays use the Saturday appearance if the skin defines one.<br>
Public holidays are loaded from the holiday list (`holidays.txt`) in the language folder. If a holiday list matching the country in your computer's regional settings exists, such as `holidays-JP.txt`, it takes priority.

## Types of events

Events displayed in the Calendar come from 3 sources.

- **Your events**<br>
  These are events registered in [Schedule editing](schedule.md). They are saved as an iCalendar file at `data\schedule\schedule.ics` in the SSP folder.
- **Events registered by ghosts**<br>
  These are events registered by ghosts using `\![execute,schedule-add]`. They are saved separately from your events in `data\schedule\ghost\schedule.ics` and shared by all ghosts. You can view them in the Calendar, but you cannot edit them. To delete them all, use “[Delete all](menu.md#すべて削除)→Events registered by ghosts” in the menu.
- **Schedule sensor events**<br>
  These are events retrieved from the Internet. You can view them in the Calendar, but you cannot edit them. For details, see “Schedule sensor” below.

## Having ghosts read events aloud

Ghosts read events aloud in the following situations. Events are not read aloud when no ghost is running.

- **From the menu**<br>
  Select “Read events” to hear a list of events for the selected date, or “Today's events” to hear today's list.
- **When an event is about to start**<br>
  By default, notification occurs 5 minutes before the start. If an event has a specified notification time (as with events registered by a Schedule sensor or a ghost), that time is used instead. Events without a specified start time trigger a notification around 23:55 the previous day (when the notification time is 5 minutes).<br>
  This applies to events for today and tomorrow.
- **When you hover the mouse pointer over a mark below a date**<br>
  Hold the pointer still over a mark indicating an event type for about 1 second to hear the event read aloud. Both past and upcoming events are read aloud.

This alone is much like an ordinary scheduler, but a ghost that supports Calendar events will react according to the event type. For example, it might look anxious if the type is “Deadline”.<br>
If the ghost does not support these events, SSP reads them aloud instead. When you hover over a mark, it uses the event's Sakura Script. If there is no Sakura Script, it uses the title and details. When an event is about to start, it reads the title and details, followed by the Sakura Script if one is present.

!!! tip "ヒント"

    Even if you specify a notification sound for an event, the sound will not play when the ghost handles the event notification itself.

## Schedule sensor

A “Schedule sensor” is a component that retrieves events from an Internet calendar (in iCalendar format). UKADOC also calls it a “calendar plugin”. Once you install a sensor, events from its source appear in the Calendar.

- You can update a sensor manually by selecting it from “Schedule sensor” in the Calendar menu. A dialog may appear asking for permission to connect to the network.
- All installed sensors are also updated automatically shortly after startup and every 30 minutes thereafter. They are not updated automatically when SSP is started in read-only mode (`--option readonly`).
- Each update completely replaces the previously retrieved events. They are kept separate from your own events, and you can view them in the Calendar but cannot edit them.
- Sakura Script included in events retrieved from a sensor is played under the same rules as scripts received from external sources.
- You can view a list of installed sensors in Explorer under the “Schedule sensor” type.

For details about each sensor's features, see its documentation.<br>
The former schedule submission feature has been discontinued.

## Calendar skins

You can change the Calendar's appearance by switching skins. Layouts vary greatly between skins, but their functionality remains the same. Switch skins from “Skin” in the menu, and view installed skins in Explorer under the “Calendar skin” type.<br>
You can change the size under “Display scale” in the menu and the opacity under “[Display](../../config/disp.md)” in Preferences.

Specifications for Calendar events and Sakura Script for ghost authors are available in [UKADOC](http://ssp.shillest.net/ukadoc/manual/index.html).
