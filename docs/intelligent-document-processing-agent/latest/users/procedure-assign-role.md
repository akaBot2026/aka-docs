---
title: "Change a user's roles"
description: "Change an active user's roles or the roles granted by a pending invitation."
sidebar_position: 201
---

:::note Required permissions

`user.roles.assign`

:::

## Steps

1. Open **Settings → User Management** and find the user (**Search...**).
2. Open the row's **Actions** menu and choose **Assign Role**.
3. In **Assign Role**, select or clear roles. At least one role must stay selected.

   ![Assign Role dialog with the role picker highlighted (3) and Save highlighted (4)](/static/img/scale-xtract/users/assign-role-dialog.webp)

4. Click **Save**. The new permissions apply to the user's next requests.

**Assign Role** is not offered for deactivated users or on an administrator's own row. Only another Intelligent Document Processing Agent administrator can manage an administrator's roles.

## Related

**Rules**

- [User and role assignment rules](./constraint-membership-rules.md)
