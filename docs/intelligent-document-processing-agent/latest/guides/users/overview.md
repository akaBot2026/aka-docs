---
title: "Users"
description: "Give colleagues access, change their roles, and deactivate, reactivate or delete users."
id: overview
sidebar_label: "Users"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Users

Give colleagues access, change their roles, and deactivate, reactivate or delete users.

## Pages in this section

- [Add users](./add-user.md) — Add a user directly or send email invitations. Either way you choose the roles they get. If the company uses the ScaleX App Catalog to control access to Intelligent Document Processing Agent, the person also needs a grant there.
- [Change roles](./change-roles.md) — What a user can do is the sum of their roles' permissions.
- [Deactivate a user](./deactivate.md) — Deactivating removes access and roles. The person's company account stays.
- [Reactivate a user](./reactivate.md) — Reactivated users get only the roles you pick again.
- [Delete a user](./delete.md) — Delete only when the record no longer needs to appear in User Management. To revoke access while keeping the option to restore it, deactivate the user instead.

## Membership rules

- Every active user must keep at least one role ("Select at least one role."). To take away all access, deactivate the user instead.
- You cannot deactivate yourself or remove your own **Administrator** role.
- Only an Intelligent Document Processing Agent **Administrator** can grant or remove the **Administrator** role or deactivate another administrator.
- Permanent deletion requires a deactivated user. If their Intelligent Document Processing Agent access is still granted in the ScaleX App Catalog, remove it there first. Deleting a product user does not delete their ScaleX account or company membership.
- You can assign roles only if you have the "assign roles" permission.
- Adding a person who already has access to Intelligent Document Processing Agent is rejected ("This user already has access to Intelligent Document Processing Agent.").
- Where the ScaleX App Catalog controls access, a product role does not replace the portal's access grant.
- Passwords for new accounts must be at least 6 characters. The user must change it at first sign-in.
