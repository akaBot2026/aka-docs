---
title: "Permanently remove a user from Intelligent Document Processing Agent"
description: "Delete a deactivated user from the Users list without deleting their ScaleX account or company membership."
id: delete
sidebar_label: "Permanently remove a user from Intelligent Document Processing Agent"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Permanently remove a user from Intelligent Document Processing Agent

**When to use:**

- User wants to remove an inactive entry from User Management for good

Delete only when the record no longer needs to appear in User Management. To revoke access while keeping the option to restore it, deactivate the user instead.

## Ways to do this

- [Permanently delete a user](how-to/delete.md) — As an Intelligent Document Processing Agent administrator, delete a deactivated user's product record.

## See also

- [Remove a user's access](deactivate.md) — Deactivate a user so they can no longer use Intelligent Document Processing Agent.

## Before you start

- **[User and role assignment rules](../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Check that [User is deactivated](../../troubleshooting/users/deactivated.md).
   Before deleting a user, verify you are an Intelligent Document Processing Agent Administrator. Then check that the target user's status in User Management is Deactivated.
   If this requirement is not met: follow [Deactivate a user](how-to/deactivate.md).
2. [Permanently delete a user](how-to/delete.md)
   1. As an Intelligent Document Processing Agent **Administrator**, open **Settings → User Management** and find the deactivated user.
   2. If they still have Intelligent Document Processing Agent access in the ScaleX App Catalog, have a company administrator revoke it there first.
   3. Open the user's **Actions** menu and choose **Delete**. Verify the email in **Delete this user permanently?** and click **Delete** to confirm. This cannot be undone.

      ![Delete this user permanently dialog showing the demo user's email and the highlighted Delete button](/static/img/scale-xtract/users/permanent-delete.webp)

## Troubleshooting

### [Permanently delete a user](how-to/delete.md)

- If **Delete** is not available, verify that the user is deactivated and that you hold the Intelligent Document Processing Agent **Administrator** role.
