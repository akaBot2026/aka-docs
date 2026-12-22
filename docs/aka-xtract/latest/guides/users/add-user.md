---
title: "Add users"
description: "Add a user directly or send email invitations. Either way you choose the roles they get. If the company uses the ScaleX App Catalog to control access to Intelligent Document Processing Agent, the person also needs a grant there."
id: add-user
sidebar_label: "Add users"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add users

Add a user directly or send email invitations. Either way you choose the roles they get. If the company uses the ScaleX App Catalog to control access to Intelligent Document Processing Agent, the person also needs a grant there.

**When to use:**

- User wants a colleague to use Intelligent Document Processing Agent
- User wants to invite several people at once

**On this page:**

- [Add a user](#add-a-user)
- [Invite users](#invite-users)

## Add a user

**Required permissions:** `user.manage`, `user.roles.assign`

### Before you start

- **[User and role assignment rules](./overview.md#membership-rules)** — Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

### Steps

1. Open **Settings → User Management** and click **Add User**.
2. Enter the **Email** and wait for "Checking email..." to finish.  ![Add User dialog: (2) Email, (3) First Name, (4) Assign Role selector, (5) Create User button](/static/img/scale-xtract/users/add-user-dialog.webp)
3. If the email has no ScaleX account yet, enter **First Name**, **Last Name** and an initial **Password** (at least 6 characters). Existing ScaleX accounts keep their sign-in. A person already in the company only needs Intelligent Document Processing Agent roles.
4. Choose one or more roles under **Assign Role**.
5. Click **Create User**. The user appears in the list.
6. Send a new user their email and initial password. They must change the password at first sign-in. Existing ScaleX users sign in with their current password.

### Troubleshooting

- "This user already has access to Intelligent Document Processing Agent.": the person is already a member. Change their roles with [Change a user's roles](./change-roles.md).
- If access is denied by the ScaleX App Catalog, have a company administrator grant access there before adding the person in Intelligent Document Processing Agent.

## Invite users

### Steps

1. Open **Settings → User Management** and click **Invite Users**.
2. In **Email Addresses**, enter one or more emails, separated by commas, spaces or new lines.  ![Invite Users dialog: (2) Email Addresses, (3) role selector, (4) Send Invitations button](/static/img/scale-xtract/users/invite-dialog.webp)
3. Choose the roles under **Assign Role**.
4. Click **Send Invitations**. The toast "Invitations sent successfully" appears and the users are listed with status Pending.

To withdraw an invitation, open the user's **Actions** menu and choose **Cancel Invitation**.
