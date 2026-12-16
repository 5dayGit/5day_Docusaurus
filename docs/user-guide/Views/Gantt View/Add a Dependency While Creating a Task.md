# Add a Dependency While Creating a Task

## Overview

You don't have to wait until a task is created to set up its dependencies. The task creation form — Quick Add, or any other entry point where you create a task — includes a **Dependency** section, so you can link it to a Predecessor or Successor right away.

This section only appears if the **Dependency** feature is enabled for the project. Refer [Gantt View Settings](<url>).

### Add a Dependency During Creation

1. In the task creation form, hover the feature icon row to find **Dependency**, the same way you would any other feature icon.
1. Select it to open the Dependency section of the form.
1. Select **Add New Dependency**.
1. Search for and select the task you want to link, within the same project, then choose the dependency type — the picker and type selector are the same ones used in Task Details.
1. Repeat **Add New Dependency** to configure more than one dependency on the new task.

The Dependency section is collapsible, and sits at the bottom of the creation form. If you don't add any dependency, the task saves normally.

### What Happens When You Save

- Every dependency you added is created and persisted along with the new task.
- 5day.io automatically adds the inverse relationship to each linked task.
- If **Auto Reschedule** is enabled: when the new task is a Successor, its Start and Due dates may shift forward based on its Predecessor's dates; when it's a Predecessor, nothing shifts immediately unless Successors already exist for it. Any shift is recorded in the activity log.
- The new task appears in the Gantt table and as a bar in the timeline immediately, with its dependency lines already drawn.

### Validation

- You can't link the task you're creating to itself — self-selection is blocked or disabled, since the task has no identity yet to search for.
- You can only select a task you have **View** permission on; you need **Edit** permission on the new task itself, which you have by default as its creator.

### Role & Permissions

Adding, editing, and removing a dependency from the creation form follows the same rules as Task Details. Refer [Create a Dependency Between Tasks](<url>) and [Edit or Remove a Dependency](<url>).
