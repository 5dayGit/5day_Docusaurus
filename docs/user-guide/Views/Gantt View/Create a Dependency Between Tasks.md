# Create a Dependency Between Tasks

## Overview

In Gantt View, you can draw a dependency between two tasks by dragging directly on the timeline — instead of opening Task Details to set one up. 5day.io infers the most likely dependency type from where you start and end the drag, and draws the line immediately.

The task you drag **from** becomes the **Predecessor**. The task you drop **onto** becomes the **Successor**.

### Draw a Dependency

1. Hover over the edge of a task bar (the Predecessor). A small circle or handle appears at its start and end points, and your cursor changes to a crosshair or link icon.
1. Click the handle and drag toward the target bar (the Successor). A dashed line follows your cursor, and the source and target bars highlight.
1. As you drag over the target bar, both its start and end points highlight with a circle — drop on whichever point matches the relationship you want.
1. Release the mouse on the target bar's start or end point to create the dependency.

Dropping anywhere other than a bar's start or end point doesn't create a dependency.

Once you drop, the line becomes solid, and 5day.io automatically adds the inverse relationship to the linked task as well.

### How 5day.io Infers the Dependency Type

| You drag from | And drop on | Dependency created |
|--|--|--|
| End of the Predecessor bar | Start of the Successor bar | Finish-to-Start (FS) |
| Start of the Predecessor bar | Start of the Successor bar | Start-to-Start (SS) |
| End of the Predecessor bar | End of the Successor bar | Finish-to-Finish (FF) |
| Start of the Predecessor bar | End of the Successor bar | Start-to-Finish (SF) |

### Rules and Validation

- You can't drag a task to depend on itself — the line snaps back with an error: *"Cannot depend on itself."*
- You need **Edit** permission on the Predecessor task and at least **View** permission on the Successor task to create a dependency this way. If you only have View permission, you can see dependency lines but can't drag to create them.
- If **Auto Reschedule** is enabled for the project, creating a dependency can immediately shift the Successor's dates forward to respect it. Refer [Gantt View Settings](<url>).
- A valid line is solid and blue or gray; a line that's in violation right after creation turns red.

### While You Drag

A dashed temporary line follows your cursor and highlights the source and target bars, so you can see the connection forming before you release.

### After You Create a Line

Hover the new line to see a tooltip with three lines: the dependency type, the Predecessor task's name, and the Successor task's name.

To change the dependency's type, swap its direction, or remove it, refer [Edit or Remove a Dependency](<url>).
