---
title: "Reactivate a user"
description: "Give a deactivated user access to Intelligent Document Processing Agent again with the roles you choose."
id: reactivate
sidebar_label: "Reactivate a user"
sidebar_position: 7
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Reactivate a user

**Required permissions:** `user.manage`, `user.roles.assign`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and find the deactivated user.
2. Open the row's **Actions** menu and choose **Reactivate**.
3. In **Reactivate user**, pick the roles the user gets back under **Assign Role**, then click **Reactivate**. The toast "User reactivated" appears.

   ![Reactivate user dialog with the Assign Role picker and Reactivate highlighted (3)](/static/img/scale-xtract/users/reactivate-dialog.webp)

If the ScaleX App Catalog controls Intelligent Document Processing Agent access for this company, the user must also have access there.

## Used in these guides

- [Restore a user's access](../reactivate.md) — Reactivate a deactivated user with the roles you choose.
