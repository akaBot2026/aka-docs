---
title: "Change roles"
description: "What a user can do is the sum of their roles' permissions."
id: change-roles
sidebar_label: "Change roles"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change roles

What a user can do is the sum of their roles' permissions.

**When to use:**

- A user cannot open a page or button they need
- A user should have fewer rights

## Before you start

- **[User and role assignment rules](./overview.md#membership-rules)** — Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and find the user (**Search...**).
2. Open the row's **Actions** menu and choose **Assign Role**.
3. In **Assign Role**, select or clear roles. At least one role must stay selected.  ![Assign Role dialog with the role picker highlighted (3) and Save highlighted (4)](/static/img/scale-xtract/users/assign-role-dialog.webp)
4. Click **Save**. The new permissions apply to the user's next requests.

**Assign Role** is not offered for deactivated users or on an administrator's own row. Only another Intelligent Document Processing Agent administrator can manage an administrator's roles.

## Related

- [Create a role](../roles/create.md) — Create a custom role with a name, description and the permissions it grants.
- [Add a user](./add-user.md#add-a-user) — Give one person access to Intelligent Document Processing Agent by email, creating an account with an initial password if they have none.
