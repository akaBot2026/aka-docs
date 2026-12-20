---
id: groups
title: "Groups"
sidebar_label: "Groups"
sidebar_position: 2
description: "Create groups, add users, and give a group roles so many users get the same access."
displayed_sidebar: cloudSidebar
---

# Groups

A group gives the same roles to many users. Members get the roles of the group and join its organizational units. Use groups instead of assigning roles to each user one by one.

## See the groups

1. In **Accounts & groups**, click the **Groups** tab ①.
2. Optional: to see the groups of one unit, select the unit in **All units** ③.
3. To open a group, click the eye icon ④ in its row. To edit or delete a group, click **⋯** ⑤ in its row.

   ![Groups tab: unit filter, Create group button and row actions](/static/img/cloud/user-guide/2-2-groups-list.webp)

## Create a group

1. On the **Groups** tab, click **Create group** ②.
2. Enter the following information:

   | Field | Description |
   | --- | --- |
   | **Owning organizational unit** ① | The unit that owns the group, for example **CS**. |
   | **Name** ② | The group name, for example **CS Operators**. |
   | **Description** ③ | Optional. What the group does. |
   | **Roles in unit** ④ | The role that the group gets in the unit, for example **Automation Operator**. |

3. Click **Save** ⑤. To add members first, go on to the next step.

   ![Create group dialog: unit, name, description and roles](/static/img/cloud/user-guide/2-2-create-group.webp)

4. Select the members ①. The selected people show in **Selected members** ②.
5. Click **Save** ③.

   ![Create group dialog: selecting members](/static/img/cloud/user-guide/2-2-create-group-members.webp)

## Add users to a group

1. Open the group. The **Members** tab ① shows the current members.
2. Click **Add users** ③.

   ![Group details, Members tab with the Add users button](/static/img/cloud/user-guide/2-2-group-detail-members.webp)

   On this screen, the **Access** tab ② shows the roles of the group. **⋯** ④ opens more actions for the group.

3. In **Search** ①, type a name.
4. Select the users in the list ②.
5. Click **Save** ③.

   ![Add users dialog: search, user list and Save button](/static/img/cloud/user-guide/2-2-add-users.webp)

## Give a group a role in one more unit

1. Open the group and click the **Access** tab ①.
2. Click **Grant access** ② and follow the same steps as for a user. See [Give an existing user a new role](./users.md#give-an-existing-user-a-new-role).

   ![Group details, Access tab with Grant access and row actions](/static/img/cloud/user-guide/2-2-group-detail-access.webp)

## Remove a role from a group

1. Open the group and click the **Access** tab.
2. In the row of the role, click **⋯** ③.
3. Click **Revoke**.

## Related topics

- [Users](./users.md)
- [Organizational units](./organizational-units.md)
- [Manage access and roles](./manage-access-and-roles.md)
