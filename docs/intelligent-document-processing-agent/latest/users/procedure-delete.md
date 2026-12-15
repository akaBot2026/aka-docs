---
title: "Permanently delete a user"
description: "As an Intelligent Document Processing Agent administrator, delete a deactivated user's product record."
sidebar_position: 203
---

:::note Required permissions

`user.manage`

:::

## Before You Start

- [User is deactivated](./state-deactivated.md)

## Steps

1. As an Intelligent Document Processing Agent **Administrator**, open **Settings → User Management** and find the deactivated user.
2. If they still have Intelligent Document Processing Agent access in the ScaleX App Catalog, have a company administrator revoke it there first.
3. Open the user's **Actions** menu and choose **Delete**. Verify the email in **Delete this user permanently?** and click **Delete** to confirm. This cannot be undone.

   ![Delete this user permanently dialog showing the demo user's email and the highlighted Delete button](/static/img/scale-xtract/users/permanent-delete.webp)

## Failure handling

- If **Delete** is not available, verify that the user is deactivated and that you hold the Intelligent Document Processing Agent **Administrator** role.

## Related

**Rules**

- [User and role assignment rules](./constraint-membership-rules.md)
