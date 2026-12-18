## Overview

The calendar view shows your 5day.io tasks and subtasks together with your synced Google and Outlook events, in a day, week, or month layout, so you can see your project deadlines and your other commitments in one place.

Calendar View is a personal view, so unlike other views, it doesn't need to be turned on in **Project Settings → Views** — it's available to you whenever calendar integration is.

### Where to Find It

- **Project Views → Calendar.** Shows that project's tasks, alongside your synced events.
- **Project → Section Views → Calendar.** Shows that section's tasks, alongside your synced events.
- **Home → My Calendar.** Shows tasks across every project you're part of, alongside your synced events.

If you haven't connected a Google or Outlook account yet, each of these offers a **Connect** option right on the page — selecting it keeps you on that page instead of sending you to **My Settings**.

### Reading the Calendar

The calendar opens on the current month by default. Each task, subtask, and event appears as a chip, color-coded by source:

- **5day.io tasks and subtasks** — blue.
- **Google Calendar events** — green.
- **Outlook Calendar events** — purple.

Each chip always shows the same fixed set of details — there's no general customization panel for choosing which fields appear:

- Task or event title
- Start and due date
- Task type
- Assignee
- Subtask icon, when it's a subtask
- Location, shown by default

At **Home**, chips and their details also include the task's project name and section name.

### See Event Details

Hovering a chip shows a tooltip with the fields above. Selecting a chip opens a details pop-up, and what's in it depends on the source:

- **5day.io task or subtask.** Opens that item's task details page, the same as it does in List or Board View.
- **Google Calendar event.** Shows the event name, date and time, notes or description (if the event has one), and its source — for example, *"Google Calendar — Work Calendar."*
- **Outlook Calendar event.** Shows the same details, sourced from Outlook.

### Switch Views and Navigate

- Switch between **Day**, **Week**, and **Month**. Month is the default.
- Move to the previous or next day, week, or month.
- Select **Today** to jump to the current date, in your own timezone, or use the date picker to jump to any date.
- Zoom in or out, the same way you can in Timeline View.

View switching works the same way it does in Timeline View — refer [Timeline View Zoom In-Zoom Out](https://help.5day.io/docs/user-guide/Views/Timeline%20View/Timeline%20View%20Zoom%20In-Zoom%20Out) for zoom-level specifics.

### Default Sorting

Calendar View doesn't offer a manual sort option — it sorts every day's events for you, by a fixed set of rules:

- **Timed events** sort by ascending start time.
- **No-time events** sit at the bottom of the day's block.
- **All-day events** sit at the top of the day's block.
- **Multi-day events** sit at the top too, as one continuous chip spanning their dates.

When no-time, all-day, or multi-day events need to be ordered among themselves, 5day.io orders them by source: **Google Calendar**, then **Outlook Calendar**, then **5day.io tasks and subtasks**.

Week View applies this sorting per day, with multi-day events spanning across the columns they cover. Month View shows the same ordering within each day's chips, with multi-day events extended across the days they span.

### If Something's Missing

| Situation | What you see |
|--|--|
| No calendar account connected | "No calendar connected. Enable sync in Settings > Integrations," linking to Settings. |
| No tasks or events for this project | "No tasks or events found for this project. Create a task or check sync settings," linking to task creation and settings. |
| You don't have access | "Insufficient permissions. Please contact your system administrator." |
| A network issue prevents loading | "Failed to load calendar view. Check internet and retry." |
| Your plan doesn't include calendar view | An upgrade prompt for your subscription plan. |

### Subscription Association

Viewing the calendar requires the same subscription feature as the rest of calendar integration. [[CONFIRM: see the note in Calendar Integrations — a specific plan name wasn't given in the source material.]]

### Role & Permissions

What you can see in the calendar depends on your role's **Integration** permission and on your task-level roles and permissions. Refer [Control Who Can Use Calendar Integrations](<url>) and [Roles and Permissions for Tasks](https://help.5day.io/docs/user-guide/5day.io%20Structure/Task/Roles%20and%20Permission%20of%20Task?_highlight=roles).

[SCREENSHOT]
