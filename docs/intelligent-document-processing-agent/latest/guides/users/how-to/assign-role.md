---
title: "Change a user's roles"
description: "Change an active user's roles or the roles granted by a pending invitation."
id: assign-role
sidebar_label: "Change a user's roles"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change a user's roles

**Required permissions:** `user.roles.assign`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and find the user (**Search...**).
2. Open the row's **Actions** menu and choose **Assign Role**.
3. In **Assign Role**, select or clear roles. At least one role must stay selected.

   ![Assign Role dialog with the role picker highlighted (3) and Save highlighted (4)](/static/img/scale-xtract/users/assign-role-dialog.webp)

4. Click **Save**. The new permissions apply to the user's next requests.

**Assign Role** is not offered for deactivated users or on an administrator's own row. Only another Intelligent Document Processing Agent administrator can manage an administrator's roles.

## Used in these guides

- [Change what a user can do](../change-roles.md) — Change a user's roles to grant or limit their permissions.
- [Create a role](../../roles/how-to/create.md) — Create a custom role with a name, description and the permissions it grants.
- [Add a user](add-user.md) — Give one person access to Intelligent Document Processing Agent by email, creating an account with an initial password if they have none.
