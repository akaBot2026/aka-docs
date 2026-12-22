---
title: "Deactivate a user"
description: "Deactivating removes access and roles. The person's company account stays."
id: deactivate
sidebar_label: "Deactivate a user"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Deactivate a user

Deactivating removes access and roles. The person's company account stays.

**When to use:**

- An employee left or no longer needs access

## Before you start

- **[User and role assignment rules](./overview.md#membership-rules)** — Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and find the active user.
2. Open the row's **Actions** menu and choose **Deactivate**.  ![User Management list filtered to one active user, with the row's Actions menu open and Deactivate highlighted (2)](/static/img/scale-xtract/users/deactivate-menu.webp)
3. In **Deactivate this user?**, click **Deactivate**. The user loses access to Intelligent Document Processing Agent and their roles are removed.  ![Deactivate this user? dialog explaining that the user loses access and their roles, with Deactivate highlighted (3)](/static/img/scale-xtract/users/deactivate-dialog.webp)

When a deactivated user opens Intelligent Document Processing Agent, they see **Access revoked** ("Your access to Intelligent Document Processing Agent has been revoked. Please contact your administrator.") with a **Log out** button. They stay signed in to the ScaleX portal and other products.

API keys created by a user who loses the API key permission stop working. Create replacement keys if systems depend on them.

Deactivation keeps the user in the list so they can be reactivated. To remove the entry entirely, see [Permanently delete a user](./delete.md).

## Result

**User is deactivated** — **Check:** Before deleting a user, verify you are an Intelligent Document Processing Agent Administrator. Then check that the target user's status in User Management is Deactivated.

![User Management table with the Deactivated badge highlighted in the demo user's Status column](/static/img/scale-xtract/users/deactivated-row.webp)
