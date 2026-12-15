---
title: "User and role assignment rules"
description: "Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user."
sidebar_position: 400
---

- Every active user must keep at least one role ("Select at least one role."). To take away all access, deactivate the user instead.
- You cannot deactivate yourself or remove your own **Administrator** role.
- Only an Intelligent Document Processing Agent **Administrator** can grant or remove the **Administrator** role or deactivate another administrator.
- Permanent deletion requires a deactivated user. If their Intelligent Document Processing Agent access is still granted in the ScaleX App Catalog, remove it there first. Deleting a product user does not delete their ScaleX account or company membership.
- You can assign roles only if you have the "assign roles" permission.
- Adding a person who already has access to Intelligent Document Processing Agent is rejected ("This user already has access to Intelligent Document Processing Agent.").
- Where the ScaleX App Catalog controls access, a product role does not replace the portal's access grant.
- Passwords for new accounts must be at least 6 characters. The user must change it at first sign-in.
