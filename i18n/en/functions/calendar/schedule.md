# Calendar: Edit Schedule

**Double-click** a date in the Calendar to edit that day's events or add a new event.<br>
While the dialog is open, you can switch to another day's events by selecting that date in the Calendar and double-clicking it or pressing Enter.

![Schedule editing dialog (schematic)](../../assets/screenshots/functions/calendar/schedule/dialog.svg)

The diagram above illustrates the screen layout; some details differ from the actual screen.

## \[yyyy/mm/dd\] Schedule

- **1. Event list**<br>
  Events for the selected day are listed in order of start time. Events without a set time show "--:--".<br>
  The mark at the beginning identifies recurring events and read-only events (those registered by a Schedule sensor or ghost).<br>
  **Click** an event to display its details on the right, where you can edit them.

The selected date appears in the box at the upper left and in the dialog title.

## Required fields

- **2. Title**<br>
  The text entered here becomes the event title. If left blank, it becomes "(Untitled)".
- **3. Start**<br>
  Specify the event's start date. Check "Enable start time" to specify a start time as well. If unchecked, the event has no time and lasts all day.
- **3. End**<br>
  Specify when the event ends. Check "Enable end date and time" to specify an end date and time. To create an event spanning multiple days, change the end date here. If unchecked, the event takes place only on the start date.<br>
  When you change the start date, the end date shifts by the same number of days.

## Optional fields

- **4. Type**<br>
  Select a general category for the event from the list. The options are Event (general), Meeting, Appointment, Reservation (doctor, hairdresser, etc.), Deadline, Party, Date, Work/Part-time job, Outing, TV program, Recording reservation, CD release date, Game release date, Video/DVD release date, Book/Manga/Magazine release date, and Other release date.<br>
  Some ghosts respond differently depending on this value.
- **4. Notification sound**<br>
  When the start time approaches, the sound specified here plays as the event details appear in the balloon. Use the "Browse..." button to select a wav, mid, or mp3 file.<br>
  This cannot be used for events without a start time. The sound also does not play when the ghost handles event notifications itself.
- **5. Details**<br>
  Additional information about the event. You can write detailed information over multiple lines. This field is optional.
- **6. Repeat**

  You can set events to repeat weekly, monthly, or yearly. Recurrence is based on the start date.

  - **None**: A one-time event
  - **Weekly**: Repeats every week on the same day of the week as the start date
  - **Monthly**: Repeats every month on the same day of the month as the start date
  - **Yearly**: Repeats every year on the same month and day as the start date

- **7. SakuraScript**<br>
  Write what you want the ghost to say for the event in Sakura Script. You can leave this blank if you do not want the ghost to say anything in particular. You can write over multiple lines.

## Dialog buttons

- **8. "New" button**<br>
  Adds a new event. The new event has no time and its title is "(Untitled)".
- **8. "Delete" button**<br>
  Deletes the event selected in the list without confirmation. For a recurring event, the entire series is deleted, not just the occurrence on that day.
- **8. "Close" button**<br>
  Closes the dialog.

Your changes are saved automatically when you close the dialog or switch to another day in the Calendar.

## Events that cannot be edited

Events obtained from a Schedule sensor or registered by a ghost are read-only. You can view them in the list, but you cannot change or delete them.<br>
For events whose recurrence rules cannot be expressed as "None/Weekly/Monthly/Yearly" (such as an event occurring every 2 weeks obtained from an external calendar), the recurrence options cannot be changed. When you select such an event, its recurrence rule appears in the dialog title.
