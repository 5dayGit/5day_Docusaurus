**"Workload View"** is your team's capacity dashboard inside 5day.io.
It shows, at a glance, exactly how loaded each person is on each day — colored and sized to reflect their real allocated hours against their real capacity.
This lets a manager instantly spot who's overloaded, who has room for more work, and roughly how much room, without opening every task individually.

In this first phase, _Workload View_ is available at the **tenant level**. Workspace-level and project-level views, with additional configuration, will be introduced in later phases.

## Subscription Association

[[CONFIRM: plan availability for Workload View — not stated in the source material. Once confirmed, state it here the way My Work does: "Workload View is available across all subscription plans of 5day.io without any restriction," or name the plans it's limited to.]]

## Who can Access

**All users** of a tenant can open _Workload View_ once they log in — it sits under the **Home** section for everyone, irrespective of role.

Your own row always appears first. [[CONFIRM: which other users appear in your Workload View depends on a permission list that hasn't been shared yet — add the rule here once it is.]]

## How to Access

Click the **'Home'** icon in the left sidebar menu of 5day.io.

Upon clicking, you will be redirected to the **Workload View** page, where your own row and your team's rows (per your permissions) are already loaded.

<img width="3560" height="2300" alt="image" src="PASTE_SCREENSHOT_ATTACHMENT_URL_HERE" />

## How the Bar Reflects Workload

Each bar represents the **total allocated hours** for that person, on that specific day, summed across every Project they're associated with.

- If no Project filter is applied, this total includes **all** Projects that person has assigned work in.
- If a Project filter **is** applied, the total includes only the selected Project(s).

This total is calculated across the person's **entire tenant-wide allocation** — even Projects you don't personally have permission to view. You'll always see the correct aggregate number and bar, even if you can't see the underlying Project or task details behind some of those hours.

A Task or Subtask's **Estimation** field is the sole basis for its contribution to Workload. A Task or Subtask assigned to someone **without** an Estimation set is still visibly assigned to them elsewhere in the product, but it contributes **nothing** to the Workload total.

**Multi-day tasks** are divided equally across their working days (week-offs and holidays are excluded), with each day's share rounded to 2 decimal places. When a Project has **Assignee-wise Estimation** enabled, each assignee's own Estimation is divided independently across their own working days. When it's disabled, the task's shared Estimation is first split equally among its assignees, and each assignee's share is then divided across their working days — so differing Work Schedules are respected either way.

## Reading the Bar's Color and Size

Each person's **Work Schedule** defines their total work hours for the day — this is their **Benchmark**.

- If Total Hours is at or under the Benchmark, the bar is **green** and sized proportionally, so you can estimate remaining capacity at a glance.
- If Total Hours exceeds the Benchmark, the bar is **red** and always renders at full length, with no proportional sizing.

Hover any bar to see **Estimated Work: Allocated Duration/Total Duration** for that day. Hours display in your own duration display unit.

Clicking a bar has no action defined in this phase.

## Creating a Task from Workload View

You can create a task from wherever you notice the need, and the pop-up pre-fills what the view already knows.

**Add Task button.** At the top of _Workload View_. Assignee and Location are both left blank for you to choose manually.

**Project or "X More" pop-out.** Location is auto-filled to that Project. Assignee is auto-filled to the person whose row or pop-out you opened.

**A calendar day.** Click an open space in a person's cell. Assignee is auto-filled to that person; Location stays blank for manual selection.

In every entry point, **Estimation** and **Assignee** are shown directly on the pop-up's main view — never tucked behind an extra click — because both are central to what this view is for.

## Mandatory Fields and Validation

**Estimation** and **Location** are mandatory from every entry point. Pre-filling a field in some entry points saves you a step, but doesn't make it optional — submitting without Estimation, or without Assignee or Location where they're still blank, is blocked with a validation error.

5day.io never auto-fills an **inactive** user as Assignee. If the auto-filled Assignee isn't part of the selected Project, you'll see: *"Selected user is not part of Project. Kindly first add them in the project."* A validation error never clears the values you've already entered elsewhere in the form.

✅ **Pro Tip**:
Use _Workload View_ before you assign new work — a quick glance at the color of someone's bar tells you whether they have room before you ever open their task list.
