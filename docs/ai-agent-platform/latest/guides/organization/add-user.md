---
title: "Add a user directly"
description: "Create a user account with a password and roles, without sending an invitation."
id: add-user
sidebar_label: "Add a user directly"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Add a user directly

Create a user account with a password and roles, without sending an invitation.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **User Management** and click **Add User**.
2. In the **Add User** dialog, enter the **Email**, **First Name**, **Last Name** and **Password**.

   ![Add User dialog: Email, First Name, Last Name, Roles, Tags, Password; Cancel and Create User buttons](/static/img/ai-agent-platform/control-room/user-add-dialog.webp)
3. Choose one to three **Roles**: IT Operator, Developer, Business User. Choose **Tags** if needed.
4. Click **Create User**. The message "User created successfully!" appears and the user is in the list.

## Failure handling

- "Invalid email address", "First name must be at least 2 characters", "Last name must be at least 2 characters",
  "Password must be at least 8 characters", "Please select at least one role": fix the field.
- The **Invite Existing User** dialog appears: the email already has an account. Click **Yes, Invite User** to invite them
  to the organization instead of creating a new account.
- "Failed to save user": try again later.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Add users to the system](overview.md) — Invite or create accounts for new users and assign the IT Operator, Developer or Business User role.
