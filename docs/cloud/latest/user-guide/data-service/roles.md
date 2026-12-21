---
id: roles
title: "Roles"
sidebar_label: "Roles"
sidebar_position: 5
description: "Review the built-in Data Service roles and create a custom role with the permissions you need."
displayed_sidebar: cloudSidebar
---

# Roles

A role is a set of permissions that you give to users, agents and tokens in Data Service. Use the **Roles** page to review the built-in roles and to create custom roles.

## Review the roles

In the left menu of Data Service, click **Roles** ①. Data Service has four built-in roles:

- **Administrator**: full access to access, roles, entity schema and all entity data.
- **Designer**: can view and manage the entity schema, without access to records or users.
- **Data Writer**: can create, read, edit and delete all records, without schema or access management.
- **Data Reader**: read-only access to all records.

![Roles page with the four built-in roles, the Assigned column, the actions menu and Create role](/static/img/cloud/user-guide/4-5-ds-roles.webp)

The **Assigned** column ② shows the number of users with the role. The **⋮** menu ③ at the end of a row lists more actions. **Create role** ④ creates a custom role.

## Create a custom role

1. On the **Roles** page, click **Create role**.
2. In **Role name** ①, type the name, for example **Supplier Editor**.
3. In **Organization unit** ②, select the unit.
4. Optional: in **Description**, type a description.
5. In **Admin Permissions** ③, select **Manage Users and Permissions** if the role must manage access.
6. In **Entity Permissions** ④, select **View Entities** or **Customize Entities**.
7. In **Data Permissions** ⑤, click **+ Add Entity**, select the entity, then select **Create**, **Read**, **Edit** and **Delete** as needed.
8. Click **Save** ⑥.

   ![Create role dialog: role name, organization unit, description, admin, entity and data permissions, Save](/static/img/cloud/user-guide/4-5-ds-create-role.webp)

## Related topics

- [Manage access](./manage-access.md)
