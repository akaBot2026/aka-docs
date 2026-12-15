---
title: "User and role assignment rules"
description: "Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user."
id: membership-rules
sidebar_label: "User and role assignment rules"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# User and role assignment rules

**Requirement level:** Required

- Every active user must keep at least one role ("Select at least one role."). To take away all access, deactivate the user instead.
- You cannot deactivate yourself or remove your own **Administrator** role.
- Only an Intelligent Document Processing Agent **Administrator** can grant or remove the **Administrator** role or deactivate another administrator.
- Permanent deletion requires a deactivated user. If their Intelligent Document Processing Agent access is still granted in the ScaleX App Catalog, remove it there first. Deleting a product user does not delete their ScaleX account or company membership.
- You can assign roles only if you have the "assign roles" permission.
- Adding a person who already has access to Intelligent Document Processing Agent is rejected ("This user already has access to Intelligent Document Processing Agent.").
- Where the ScaleX App Catalog controls access, a product role does not replace the portal's access grant.
- Passwords for new accounts must be at least 6 characters. The user must change it at first sign-in.

## Used in these guides

- [Add a user](../../guides/users/how-to/add-user.md) — Give one person access to Intelligent Document Processing Agent by email, creating an account with an initial password if they have none.
- [Change a user's roles](../../guides/users/how-to/assign-role.md) — Change an active user's roles or the roles granted by a pending invitation.
- [Deactivate a user](../../guides/users/how-to/deactivate.md) — Remove a user's access to Intelligent Document Processing Agent and their roles, while their account stays in the company.
- [Permanently delete a user](../../guides/users/how-to/delete.md) — As an Intelligent Document Processing Agent administrator, delete a deactivated user's product record.
- [Invite users by email](../../guides/users/how-to/invite-users.md) — Send invitations to one or more email addresses with the roles they will get.
- [Reactivate a user](../../guides/users/how-to/reactivate.md) — Give a deactivated user access to Intelligent Document Processing Agent again with the roles you choose.
