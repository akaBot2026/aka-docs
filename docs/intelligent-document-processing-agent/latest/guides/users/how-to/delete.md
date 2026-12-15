---
title: "Permanently delete a user"
description: "As an Intelligent Document Processing Agent administrator, delete a deactivated user's product record."
id: delete
sidebar_label: "Permanently delete a user"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Permanently delete a user

**Required permissions:** `user.manage`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. As an Intelligent Document Processing Agent **Administrator**, open **Settings → User Management** and find the deactivated user.
2. If they still have Intelligent Document Processing Agent access in the ScaleX App Catalog, have a company administrator revoke it there first.
3. Open the user's **Actions** menu and choose **Delete**. Verify the email in **Delete this user permanently?** and click **Delete** to confirm. This cannot be undone.

   ![Delete this user permanently dialog showing the demo user's email and the highlighted Delete button](/static/img/scale-xtract/users/permanent-delete.webp)

## Troubleshooting

- If **Delete** is not available, verify that the user is deactivated and that you hold the Intelligent Document Processing Agent **Administrator** role.

## Prerequisites to check

- [User is deactivated](../../../troubleshooting/users/deactivated.md) — The user's Intelligent Document Processing Agent access is revoked but their entry still appears in User Management.

## Used in these guides

- [Permanently remove a user from Intelligent Document Processing Agent](../delete.md) — Delete a deactivated user from the Users list without deleting their ScaleX account or company membership.
- [Deactivate a user](deactivate.md) — Remove a user's access to Intelligent Document Processing Agent and their roles, while their account stays in the company.
