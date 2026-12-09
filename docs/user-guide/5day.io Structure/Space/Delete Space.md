# Delete Space

Space organizes Projects, Sections, Tasks, and Subtasks within a Workspace. 
Deleting a Space removes it and all its associated data, such as Projects and Tasks, from the Workspace. This action is permanent and should be performed with caution.

## Permission Set

To delete a Space, you need the **Delete Space** permission. Each default role has this level:

| Role | Delete Space |
|---|---|
| Account Owner | All Spaces |
| Account Admin | All Spaces |
| Manager | Related: Spaces that contain a Project where they are Project Owner or Project Member |
| Member | None |
| External Member | None |
| Guest | None |

These are the default roles. On the Scale plan, a custom role can have its own level for this permission. To see the full list of levels, refer to [Roles and Permission of Space](https://help.5day.io/docs/user-guide/5day.io%20Structure/Space/Roles%20and%20Permission%20of%20Space).


## Delete Space
There are two main ways to initiate the deletion of a Space

| Method | Navigation Path | Description |
|--|--|--|
| Workspace Settings | Workspace -> Spaces -> List of Spaces -> More Menu -> Delete| Delete from the central list of all Spaces within a Workspace |
| Space View | Space List or Board View -> More Menu (⋮) beside Space name -> Delete | Quick access for directly deleting a specific Space. |

<img width="1618" height="1029" alt="image" src="https://github.com/user-attachments/assets/cc83da5e-0f9c-4a25-8dcc-35fc6bf85009" />

<img width="1618" height="1029" alt="image" src="https://github.com/user-attachments/assets/d4566f5d-7609-44e8-a515-0ba39e067ffe" />


### Deletion Process

When you select the Delete option, the following steps occur:

**Confirmation Prompt**: You will be prompted to confirm the deletion to prevent accidental data loss.

**Permission Check**: Only users with ‘Delete permissions’ for the Space can delete it.

**Data Removal**: All associated Projects, Sections, Tasks, and Subtasks within the Space are permanently deleted.

<img width="1618" height="1029" alt="image" src="https://github.com/user-attachments/assets/532e8293-f01c-4420-ba1b-8f8d1a912f97" />

**Quick Note**
Deleting a Space is irreversible. Ensure you back up any critical data before proceeding. 
If you need to preserve specific Projects or Tasks, consider moving them to another Space first.  For more details refer [Move Project](https://github.com/5dayGit/5day_Docusaurus/blob/main/docs/user-guide/5day.io%20Structure/project/Move%20Project.md).

## Other References

To add a new space , refer to the [Add Space](https://github.com/5dayGit/5day_Docusaurus/blob/main/docs/user-guide/5day.io%20Structure/Space/Add%20Space.md).

To explore all created spaces, refer to the [List of Spaces](https://github.com/5dayGit/5day_Docusaurus/blob/main/docs/user-guide/5day.io%20Structure/Space/List%20of%20Spaces.md).

