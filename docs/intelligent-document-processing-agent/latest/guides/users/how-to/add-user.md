---
title: "Add a user"
description: "Give one person access to Intelligent Document Processing Agent by email, creating an account with an initial password if they have none."
id: add-user
sidebar_label: "Add a user"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add a user

**Required permissions:** `user.manage`, `user.roles.assign`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and click **Add User**.
2. Enter the **Email** and wait for "Checking email..." to finish.

   ![Add User dialog: (2) Email, (3) First Name, (4) Assign Role selector, (5) Create User button](/static/img/scale-xtract/users/add-user-dialog.webp)

3. If the email has no ScaleX account yet, enter **First Name**, **Last Name** and an initial **Password** (at least 6 characters). Existing ScaleX accounts keep their sign-in. A person already in the company only needs Intelligent Document Processing Agent roles.
4. Choose one or more roles under **Assign Role**.
5. Click **Create User**. The user appears in the list.
6. Send a new user their email and initial password. They must change the password at first sign-in. Existing ScaleX users sign in with their current password.

## Troubleshooting

- "This user already has access to Intelligent Document Processing Agent.": the person is already a member. Change their roles with [Change a user's roles](assign-role.md).
- If access is denied by the ScaleX App Catalog, have a company administrator grant access there before adding the person in Intelligent Document Processing Agent.

## Used in these guides

- [Give a colleague access to Intelligent Document Processing Agent](../add-user.md) — Add or invite users to your organization and choose their roles.
