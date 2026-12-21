---
id: center-access-and-roles
title: "Center access and roles"
sidebar_label: "Center access and roles"
sidebar_position: 15
description: "Assign Center roles to users and groups, set resource sharing defaults, and create custom Center roles."
displayed_sidebar: cloudSidebar
---

# Center access and roles

Suite roles for a unit are managed in the Portal and grant Center access automatically. The Center roles described here add Center-specific permissions to a user or group. A role is a set of permissions on Center resources. Users get access to a resource through their roles.

## Before you start

- You need the Organization Unit Administrator or System Administrator role to use the Center administration tabs.
- The user or group must already have a Suite role in the unit. To manage Suite roles, see [Manage access and roles](../administration/manage-access-and-roles.md).

## View Center roles of users and groups

1. In the left menu of Center, click **Administration**. The **Manage Access** tab opens.
2. Read the list. The **Center roles** column ④ shows the Center roles of each user or group.

   ![Manage Access tab: administration tabs, resource sharing defaults and the Center roles of a group](/static/img/cloud/user-guide/3-15-center-manage-access.webp)

The administration tabs ① are **Roles**, **Manage Access**, **Webhook**, **Credential stores**, **Mass install**, **Personal Access Tokens (PAT)**, **Audit Logs**, **Clean Data** and **Refresh Data**.

To manage Suite roles, click **Manage Suite roles in the Portal** ②. The Manage access page of the Portal opens.

## Set resource sharing defaults

In **Resource Sharing Defaults** ③, select the options that apply:

- **New Agents default to Public**
- **New Common Assets default to Public**
- **New Queues default to Public**

When you select an option, new resources of that kind are public by default.

## Assign Center roles

1. On the **Manage Access** tab, click **Assign roles** ⑥.
2. In **User or group** ①, select the user or group. The list contains users and groups that have a Suite role in the unit.
3. In **Center roles** ②, select the roles.
4. Click **Save** ③.

   ![Assign roles dialog: user or group, Center roles and Save](/static/img/cloud/user-guide/3-15-assign-roles.webp)

Both fields are required.

## Change or remove Center roles

1. On the **Manage Access** tab, find the user or group in the list.
2. In the **Action** column, click **⋯** ⑤.
3. Select the action to change or remove the roles.

## View the permissions of a role

1. Click the **Roles** tab ①.
2. Find the role in the list. The **Scope** column ③ shows where the role comes from. **Suite** means the role comes from Suite.
3. Click the eye icon ② to see the permissions of the role.

   ![Roles tab: the list of Center roles with the Scope column and the Create New button](/static/img/cloud/user-guide/3-15-center-roles.webp)

The built-in roles are `ROLE_USER`, `ROLE_DEVELOPER`, `ROLE_OPERATOR`, `ROLE_VIEWER` and `ROLE_ROBOT`.

## Create a custom Center role

1. On the **Roles** tab, click **Create New** ④.
2. In **Name** ①, type the role name, for example **QUEUE_OPERATOR**.
3. For each resource, select the permission ② in the row of the resource. You can select only one option for each resource.
4. Click **Save** ③.

   ![Create a new Role dialog: role name, permission for each resource and Save](/static/img/cloud/user-guide/3-15-center-create-role.webp)

The permissions have the following meaning:

| Permission | Description |
| --- | --- |
| none | Users do not see the resource in Center. |
| view | Users can see the resource but cannot change it. |
| create | Users can see the resource and create new ones. |
| edit | Users can see and edit the resource. |
| delete | Users can delete the resource. |

## Related topics

- [Manage access and roles](../administration/manage-access-and-roles.md)
- [Webhooks](./webhooks.md)
