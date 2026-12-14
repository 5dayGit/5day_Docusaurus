In 5day.io, **workspace management capabilities** are controlled through **roles and permission sets**. These define what each user can view, create, edit, or delete within the workspace environment.

Understanding these permissions ensures the right level of control is maintained across different user roles — such as Admins, Managers, or Collaborators — while keeping the workspace secure and structured.

## Check what your role allows

Account roles and their feature permissions are managed under **Security and Permissions**. To check workspace access, review the role’s **Workspace** feature permissions and the scope set for each action. Opening account administration screens also depends on access to the relevant account settings.

### Workspace actions

- **View** controls which workspaces you can open.

- **Add** controls whether you can create a workspace. The account’s plan limits still apply.

- **Edit** controls who can manage workspace details, people, and settings such as timesheets, status workflows, and task types.

- **Delete** controls which workspaces you can permanently remove.

### Access scopes

- **All** applies across the account for the selected action.

- **Own** limits an action to workspaces you own.

- **Related** limits an action to workspaces you own or belong to.

- **None** means the role cannot perform that action.

### Workspace permission matrix

- **View**

  - **All**. View any workspace.

  - **Related**. View workspaces you own or belong to.

  - **None**. No view access.

- **Add**

  - **All**. Create a workspace when the plan allows it.

 - **None**. Cannot create a workspace.

- **Edit**

  - **All**. Edit any workspace.

  - **Own**. Edit workspaces you own.

  - **Related**. Edit workspaces you own or belong to.

  - **None**. Cannot edit a workspace.

- **Delete**

  - **All**. Delete any workspace.

  - **Own**. Delete workspaces you own.

  - **Related**. Delete workspaces you own or belong to.

  - **None**. Cannot delete a workspace.

Each row describes the scope of that action. For example, a role with **View** set to **Related** and **Delete** set to **None** can open a workspace it belongs to. Its **Delete** setting prevents workspace deletion.

<img width="3560" height="2300" alt="image" src="https://github.com/user-attachments/assets/12aec9b0-385f-4a95-96d9-3a532843a175" />

## Choose permissions for a role

Give each role the access it needs. For example, a department lead who maintains a workspace they own may need **Edit** set to **Own**. Give **Delete** access to the people responsible for permanent workspace removals. Check project permissions separately when someone needs access to a specific project.

## Related guides

- [Account roles and permissions](https://help.5day.io/docs/user-guide/Account%20Management/Roles%20Permissions/Intro%20to%20Security%20Permissions/)

- [Manage people in a workspace](https://help.5day.io/docs/user-guide/5day.io%20Structure/Workspace/People%20at%20Workspace/)

- [Change a workspace owner](https://help.5day.io/docs/user-guide/5day.io%20Structure/Workspace/Workspace%20Owner/)
