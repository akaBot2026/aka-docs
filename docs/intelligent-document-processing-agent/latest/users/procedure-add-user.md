---
title: "Add a user"
description: "Give one person access to Intelligent Document Processing Agent by email, creating an account with an initial password if they have none."
sidebar_position: 200
---

:::note Required permissions

`user.manage`, `user.roles.assign`

:::

## Steps

1. Open **Settings → User Management** and click **Add User**.
2. Enter the **Email** and wait for "Checking email..." to finish.

   ![Add User dialog: (2) Email, (3) First Name, (4) Assign Role selector, (5) Create User button](/static/img/scale-xtract/users/add-user-dialog.webp)

3. If the email has no ScaleX account yet, enter **First Name**, **Last Name** and an initial **Password** (at least 6 characters). Existing ScaleX accounts keep their sign-in. A person already in the company only needs Intelligent Document Processing Agent roles.
4. Choose one or more roles under **Assign Role**.
5. Click **Create User**. The user appears in the list.
6. Send a new user their email and initial password. They must change the password at first sign-in. Existing ScaleX users sign in with their current password.

## Failure handling

- "This user already has access to Intelligent Document Processing Agent.": the person is already a member. Change their roles with [Change a user's roles](./procedure-assign-role.md).
- If access is denied by the ScaleX App Catalog, have a company administrator grant access there before adding the person in Intelligent Document Processing Agent.

## Related

**Rules**

- [User and role assignment rules](./constraint-membership-rules.md)
