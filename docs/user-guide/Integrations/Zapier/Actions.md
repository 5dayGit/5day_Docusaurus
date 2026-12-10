# Zapier Actions

When you use 5day.io as an **Action** in Zapier, an event in another app creates a Task in 5day.io. For example, a new form response can become a Task in your Content Requests Project.

## Supported Action: Create Task

Creates a new Task in the Project you choose.

| Field | Required | Description |
|---|---|---|
| Project | Yes | The Project the Task is created in |
| Task Name | Yes | The Task's title, often mapped from the other app, such as the form's subject line |
| Task Type | No | Uses the Project's default if left empty |
| Task Status | No | The starting status |
| Assignee | No | The person responsible |
| Start Date | No | When work begins |
| Due Date | No | When it is due |
| Section | No | The Section inside the Project |
| Priority | No | The Task's priority |
| Budget Type | No | Available only when Project Finance is turned on |
| Description | No | Details for the Task |

## Example

A Typeform submission creates a Task in **Content Requests**:

1. Trigger: **Typeform** → **New Entry**.
2. Action: **5day.io** → **Create Task**.
3. Map **Task Name** to the form's "Request title" field and **Due Date** to "Needed by".
4. Set **Project** to Content Requests and **Section** to Inbox.
5. Test the step and publish the Zap.

:::note
To create Tasks through Zapier, the connected user needs **Edit Project** and **Add Task** permission in that Project.
:::

## Other References

To set up the integration, refer to [Intro to Zapier Integration](https://help.5day.io/docs/user-guide/Integrations/Zapier/Intro%20to%20Zapier%20Integration).

To start Zaps from new 5day.io Tasks, refer to [Triggers](https://help.5day.io/docs/user-guide/Integrations/Zapier/Triggers).

To turn Zapier on for your account, refer to [Enable or Disable Zapier Integration](https://help.5day.io/docs/user-guide/Integrations/Zapier/Enable%20or%20Disable%20Zapier%20Integration).

