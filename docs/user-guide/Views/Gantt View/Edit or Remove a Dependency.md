# Edit or Remove a Dependency

## Overview

Once a dependency line exists in Gantt View, you can remove it in one click, or open it to change its type, swap its direction, or correct a mistake — without leaving the timeline.

### Hover a Dependency Line

Hovering an existing dependency line highlights it (thicker, with a glow), and gives you two options:

- **Remove Dependency.** A cross icon appears on the line. Hovering it shows the tooltip *"Remove Dependency."* Selecting it removes the dependency between the two tasks immediately — 5day.io logs the change in both tasks' activity stream and triggers the related notifications.
- **Click the line.** Opens the **Edit Dependency** pop-up described below.

### Edit a Dependency

1. Click the dependency line. The **Edit Dependency** pop-up opens, with the same presentation and behavior as the Dependencies section of Task Details.
1. The pop-up shows the **Predecessor Task**, the **Type of Dependency**, and the **Successor Task**, and includes a **Swap** icon to reverse the Predecessor and Successor.
1. Change what you need, then select **Save**. 5day.io validates the change the same way it validates a new dependency; if there's no violation, it saves the update and closes the pop-up.
1. To remove the dependency from this pop-up instead, select **Delete Dependency**. 5day.io deletes it and returns you to the page or task you opened the line from.

### If the Edit Causes a Violation

If your change creates a conflict — for example, the Successor is now set to start before the Predecessor finishes, on a Finish-to-Start dependency — the line turns red, and a tooltip explains the issue.

### Staying in Sync

An edit or removal updates instantly in:

- The Gantt timeline, including redrawing the line and repositioning any bars whose dates shifted.
- The Dependencies section of Task Details, on both the Predecessor and the Successor.
- The activity stream, with the precise change logged.

### Role & Permissions

- Editing a dependency requires **Edit** permission on the Predecessor task, and at least **View** permission on the Successor.
- If you only have View permission, dependency lines are visible but not interactive — no hover highlight, and clicking does nothing.

For complete details, refer [Roles and Permissions for Tasks](https://help.5day.io/docs/user-guide/5day.io%20Structure/Task/Roles%20and%20Permission%20of%20Task?_highlight=roles).
