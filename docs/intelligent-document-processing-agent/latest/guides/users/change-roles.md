---
title: "Change what a user can do"
description: "Change a user's roles to grant or limit their permissions."
id: change-roles
sidebar_label: "Change what a user can do"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change what a user can do

**When to use:**

- A user cannot open a page or button they need
- A user should have fewer rights

What a user can do is the sum of their roles' permissions.

## Ways to do this

- [Change a user's roles](how-to/assign-role.md) — Change an active user's roles or the roles granted by a pending invitation.

## Before you start

- **[User and role assignment rules](../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

[Change a user's roles](how-to/assign-role.md)

1. Open **Settings → User Management** and find the user (**Search...**).
2. Open the row's **Actions** menu and choose **Assign Role**.
3. In **Assign Role**, select or clear roles. At least one role must stay selected.

   ![Assign Role dialog with the role picker highlighted (3) and Save highlighted (4)](/static/img/scale-xtract/users/assign-role-dialog.webp)

4. Click **Save**. The new permissions apply to the user's next requests.

**Assign Role** is not offered for deactivated users or on an administrator's own row. Only another Intelligent Document Processing Agent administrator can manage an administrator's roles.
