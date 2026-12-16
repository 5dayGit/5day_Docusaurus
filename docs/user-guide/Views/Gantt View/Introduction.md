# Gantt View

## Overview

**Gantt View** gives you a classic project-scheduling layout: a task table on the left and a horizontal timeline on the right, with task dependencies drawn directly between the bars.

It's built for teams that need to see not just *when* each task happens, but *how* tasks depend on each other — so you can plan sequencing, spot hand-offs, and understand the knock-on effect of a date change before it happens.

Gantt View is available at the **Project** level and at the **Section** level, for every section within that project.

<img width="1618" height="1029" alt="image" src="https://github.com/user-attachments/assets/03efd21c-322f-4f58-be0a-d33cdeea202b" />


### What You Can Do in Gantt View

#### View Task Bars

Every task and subtask in the project appears as a horizontal bar in the Active Panel, positioned by its Start Date and Due Date. Refer [Display Timeline Bars in Gantt View](<url>) for how bars are drawn, colored, and kept in sync with the table.

#### Create Dependencies by Dragging

Drag from the edge of one task bar to another to link them, and 5day.io infers the dependency type from where you start and end the drag. Refer [Create a Dependency Between Tasks](<url>).

#### Edit or Remove Dependencies

Hover or click an existing dependency line to change its type, swap direction, or remove it. Refer [Edit or Remove a Dependency](<url>).

#### Add Dependencies While Creating a Task

Set up a task's dependencies right in the creation form, instead of adding them afterward. Refer [Add a Dependency While Creating a Task](<url>).

#### Configure Gantt and Dependency Settings

Turn dependency-related behavior, such as Auto Reschedule, on or off for the project. Refer [Gantt View Settings](<url>).

#### Carry Dependencies into Templates

Save a project as a template with its dependencies intact, or choose whether to bring them into a new project created from one. Refer [Save Dependencies in a Project Template](<url>).

Search, sort, filter, Group By, zoom, customize, unscheduled tasks, and drag-and-drop rescheduling in Gantt View all work the same way they do in **Timeline View**. Refer [Timeline View](https://help.5day.io/docs/user-guide/Views/Timeline%20View/Intro%20to%20Timeline%20View) and [Timeline View Zoom In-Zoom Out](https://help.5day.io/docs/user-guide/Views/Timeline%20View/Timeline%20View%20Zoom%20In-Zoom%20Out) for those.

### Subscription Association
Gantt View is included in the Growth and Scale plan 

### Role & Permissions

Gantt View follows the same task-level roles and permissions used across 5day.io, with one addition specific to dependencies:

- You need **View** permission on a task to see dependency lines connected to it.
- You need **Edit** permission on the predecessor task to create, edit, or remove a dependency from it. You don't need Edit permission on the successor task to link it as one.
- If you only have View permission, dependency lines are visible but not interactive — no hover highlight, no drag handles, no click response.

For complete details, refer [Roles and Permissions for Tasks](https://help.5day.io/docs/user-guide/5day.io%20Structure/Task/Roles%20and%20Permission%20of%20Task?_highlight=roles).

### How to Access Gantt View

1. Open the project or section where you want to view dependencies.
1. In the view switcher, select **Gantt**.
1. The project or section opens in Gantt View, with the task table on the left and the timeline panel on the right.
