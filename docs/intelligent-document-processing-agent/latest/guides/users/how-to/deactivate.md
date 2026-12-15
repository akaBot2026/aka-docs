---
title: "Deactivate a user"
description: "Remove a user's access to Intelligent Document Processing Agent and their roles, while their account stays in the company."
id: deactivate
sidebar_label: "Deactivate a user"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Deactivate a user

**Required permissions:** `user.manage`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and find the active user.
2. Open the row's **Actions** menu and choose **Deactivate**.

   ![User Management list filtered to one active user, with the row's Actions menu open and Deactivate highlighted (2)](/static/img/scale-xtract/users/deactivate-menu.webp)

3. In **Deactivate this user?**, click **Deactivate**. The user loses access to Intelligent Document Processing Agent and their roles are removed.

   ![Deactivate this user? dialog explaining that the user loses access and their roles, with Deactivate highlighted (3)](/static/img/scale-xtract/users/deactivate-dialog.webp)

When a deactivated user opens Intelligent Document Processing Agent, they see **Access revoked** ("Your access to Intelligent Document Processing Agent has been revoked. Please contact your administrator.") with a **Log out** button. They stay signed in to the ScaleX portal and other products.

API keys created by a user who loses the API key permission stop working. Create replacement keys if systems depend on them.

Deactivation keeps the user in the list so they can be reactivated. To remove the entry entirely, see [Permanently delete a user](delete.md).

## Result

- [User is deactivated](../../../troubleshooting/users/deactivated.md) — The user's Intelligent Document Processing Agent access is revoked but their entry still appears in User Management.

## Used in these guides

- [Remove a user's access](../deactivate.md) — Deactivate a user so they can no longer use Intelligent Document Processing Agent.
