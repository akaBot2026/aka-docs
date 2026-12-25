---
title: "Delete a user"
description: "Delete only when the record no longer needs to appear in User Management. To revoke access while keeping the option to restore it, deactivate the user instead."
id: delete
sidebar_label: "Delete a user"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a user

Delete only when the record no longer needs to appear in User Management. To revoke access while keeping the option to restore it, deactivate the user instead.

**When to use:**

- User wants to remove an inactive entry from User Management for good

## Before you start

- **[User and role assignment rules](./overview.md#membership-rules)** — Active users need a product role. Only an Akabot Vision administrator can manage another administrator or delete a deactivated user.
- **[User is deactivated](./deactivate.md#result)** — The user's Akabot Vision access is revoked but their entry still appears in User Management.

## Steps

1. As an Akabot Vision **Administrator**, open **Settings → User Management** and find the deactivated user.
2. If they still have Akabot Vision access in the ScaleX App Catalog, have a company administrator revoke it there first.
3. Open the user's **Actions** menu and choose **Delete**. Verify the email in **Delete this user permanently?** and click **Delete** to confirm. This cannot be undone.  ![Delete this user permanently dialog showing the demo user's email and the highlighted Delete button](/static/img/scale-xtract/users/permanent-delete.webp)

## Troubleshooting

- If **Delete** is not available, verify that the user is deactivated and that you hold the Akabot Vision **Administrator** role.
