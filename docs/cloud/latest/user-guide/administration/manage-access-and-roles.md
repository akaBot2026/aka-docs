---
id: manage-access-and-roles
title: "Manage access and roles"
sidebar_label: "Manage access and roles"
sidebar_position: 4
description: "See who has which role, check the access of a user, and create custom roles."
displayed_sidebar: cloudSidebar
---

# Manage access and roles

Roles control what users and groups can do in the services and in Administration. Use **Manage access** to see role assignments, check the effective access of a user, and create custom roles.

## See who has which role

1. In **Administration**, click **Manage access**. The **Role assignments** tab ① opens.
2. To show one unit or one role, use the filters ④.
3. Optional: to download the list, click **Export** ⑥.
4. Optional: to give a role to a user or a group, click **Grant access** ⑦.

   ![Role assignments tab: filters, Check access, Export and Grant access](/static/img/cloud/user-guide/2-4-role-assignments.webp)

   The **Roles** tab ② shows the list of roles. **How access works** ③ opens a short help about roles. **Check access** ⑤ shows the effective access of one user.

## Read how access works

1. On the **Role assignments** tab, click **How access works**.

   ![How access works panel](/static/img/cloud/user-guide/2-4-how-access-works.webp)

2. Read the rules:
   - Global roles manage Portal administration. Organizational unit roles control work in Center, Data Service and Integration Service.
   - Users get roles directly or through groups. Effective access combines all roles and uses the highest level.
   - Only administration goes down the unit tree. Other unit roles apply only to the unit where they are assigned.

## Check the access of a user

1. On the **Role assignments** tab, click **Check access**.
2. In **User** ①, select the user.
3. Optional: in **Organizational unit** ②, select a unit.
4. Read the roles ③ and the default role in each service ④.
5. To open the user, click **Open user details** ⑤.

   ![Check access dialog: user, unit, roles and default service roles](/static/img/cloud/user-guide/2-4-check-access.webp)

## See the roles

1. In **Manage access**, click the **Roles** tab ①.
2. To show one scope or type, use the filters ②.
3. To see a role, click the eye icon ④ in its row.
4. Check **Grants** and **Role scope** ⑤. They show what the role controls and where it applies.
5. Optional: to create a custom role, click **Create role** ③.

   ![Roles tab: filters, Create role button and role list](/static/img/cloud/user-guide/2-4-roles-list.webp)

## Create a custom role

1. On the **Roles** tab, click **Create role**.
2. Enter the following information:

   | Field | Description |
   | --- | --- |
   | **Name** ① | The role name. |
   | **Description** ② | Optional. What the role does. |
   | **Role scope** ③ | **Global** or **Organizational unit**. |

3. For each feature, select the access level ④: **None**, **View**, **Create**, **Edit** or **Delete**.
4. Click **Save** ⑤.

   ![Create role dialog: name, scope and access level per feature](/static/img/cloud/user-guide/2-4-create-role.webp)

:::note
Access levels are cumulative. **Delete** includes **Edit**, **Create** and **View**.
:::

## Related topics

- [Users](./users.md)
- [Groups](./groups.md)
- [Services](./services.md)
