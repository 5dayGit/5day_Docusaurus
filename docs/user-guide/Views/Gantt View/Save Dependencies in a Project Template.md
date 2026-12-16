# Save Dependencies in a Project Template

## Overview

When you save a project as a template, or create a new project from one, you can choose whether its task dependencies come along with it — the same way you already choose this for other parts of a template.

### Save a Project as a Template

1. Open the project, select **More**, then select **Save Via Template**.
1. Under **Task**, turn the **Dependency** field on or off.

- **Enabled.** Every task and subtask dependency in the project is stored in the template.
- **Disabled.** No dependency is stored.

If **Task** is enabled but **Subtask** is disabled, and a stored dependency was created between a task and one of its subtasks, 5day.io ignores that dependency — since the subtask itself isn't being copied into the template.

Saving a project as a template also automatically carries forward its dependency-related configuration:

- **Project Settings → Features → Dependency**, with all its configuration.
- **Project Settings → Views → Gantt View**, with its configuration.

### Create a Project from a Template

#### Onboarding

If you're creating your first project through onboarding, there's no dependency option to configure — this keeps the onboarding flow simple. If the template you're using has dependencies saved, 5day.io carries them forward into the new project automatically.

#### Any Other Template-Based Project

Outside onboarding, creating a project from a template gives you a **Dependency** choice, the same way **Dates** already works — but only when the selected template actually has dependencies saved. If the template has none, this option doesn't appear, since it wouldn't do anything.

- **Dependency is selected by default.** All tasks and subtasks created from the template keep their dependencies.
- **If you turn it off,** tasks and subtasks are still copied, but their dependencies are not.

### Role & Permissions

Saving a project as a template, and choosing its dependency settings when creating one from a template, follows the same permissions as the rest of project template management.

For complete details, refer [Roles and Permissions for Tasks](https://help.5day.io/docs/user-guide/5day.io%20Structure/Task/Roles%20and%20Permission%20of%20Task?_highlight=roles).
