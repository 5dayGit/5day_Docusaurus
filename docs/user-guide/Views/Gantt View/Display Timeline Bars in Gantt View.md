# Display Timeline Bars in Gantt View

## Overview

The Active Panel on the right side of Gantt View renders every task and subtask of the project or section as a horizontal bar, so you can read durations, overlaps, and the overall project timeline at a glance.

<img width="1618" height="1029" alt="image" src="https://github.com/user-attachments/assets/06404b72-e8c2-4cc8-8ffa-05d5c4ba7666" />


### How a Bar Is Drawn

- **Position.** The bar's left edge is the task's Start Date; its right edge is the Due Date.
- **Length.** The bar's length represents the task's duration.
- **Week-offs.** Week-offs are calculated from the task's assignee's **Work Schedule** and appear grayed out on the timeline. If you drag and drop a task onto a week-off while week-offs are set to be skipped, 5day.io automatically shifts it to the next working day.
- **Color and styling.** Same as Timeline View.
- **Hierarchy.** Parent tasks and subtasks are nested the same way they are in Timeline View.

The timeline axis at the top of the panel works the same way it does in Timeline View.

### Interacting with a Bar

- **Hover** a bar for the same preview shown in Timeline View.
- **Click** a bar to open that task's **Task Details** panel.
- **Drag an edge** to resize the task's duration. **Drag the middle** of a bar to shift both its dates together — either action triggers dependency propagation if **Auto Reschedule** is enabled for the project. Refer [Gantt View Settings](<url>).

### Staying in Sync

- Bars align vertically with their matching rows in the task table on the left, and both panels scroll together.
- Filtering, grouping, or sorting the table shows only the matching bars in the timeline panel.
- Any inline edit in the table, a dependency being added or edited, or an auto-reschedule updates the affected bars' position, size, and color instantly — for you and for anyone else viewing the same project or section.
