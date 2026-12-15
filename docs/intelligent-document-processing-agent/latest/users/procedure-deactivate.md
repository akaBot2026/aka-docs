---
title: "Deactivate a user"
description: "Remove a user's access to Intelligent Document Processing Agent and their roles, while their account stays in the company."
sidebar_position: 202
---

:::note Required permissions

`user.manage`

:::

## Steps

1. Open **Settings → User Management** and find the active user.
2. Open the row's **Actions** menu and choose **Deactivate**.

   ![User Management list filtered to one active user, with the row's Actions menu open and Deactivate highlighted (2)](/static/img/scale-xtract/users/deactivate-menu.webp)

3. In **Deactivate this user?**, click **Deactivate**. The user loses access to Intelligent Document Processing Agent and their roles are removed.

   ![Deactivate this user? dialog explaining that the user loses access and their roles, with Deactivate highlighted (3)](/static/img/scale-xtract/users/deactivate-dialog.webp)

When a deactivated user opens Intelligent Document Processing Agent, they see **Access revoked** ("Your access to Intelligent Document Processing Agent has been revoked. Please contact your administrator.") with a **Log out** button. They stay signed in to the ScaleX portal and other products.

API keys created by a user who loses the API key permission stop working. Create replacement keys if systems depend on them.

Deactivation keeps the user in the list so they can be reactivated. To remove the entry entirely, see [Permanently delete a user](./procedure-delete.md).

## Related

**Rules**

- [User and role assignment rules](./constraint-membership-rules.md)

**Result**

- [User is deactivated](./state-deactivated.md)
