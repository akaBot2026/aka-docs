---
title: "Invite users by email"
description: "Send invitations to one or more email addresses with the roles they will get."
id: invite-users
sidebar_label: "Invite users by email"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Invite users by email

**Required permissions:** `user.manage`, `user.roles.assign`

## Before you start

- **[User and role assignment rules](../../../reference/users/membership-rules.md)**\
  Active users need a product role. Only an Intelligent Document Processing Agent administrator can manage another administrator or delete a deactivated user.

## Steps

1. Open **Settings → User Management** and click **Invite Users**.
2. In **Email Addresses**, enter one or more emails, separated by commas, spaces or new lines.

   ![Invite Users dialog: (2) Email Addresses, (3) role selector, (4) Send Invitations button](/static/img/scale-xtract/users/invite-dialog.webp)

3. Choose the roles under **Assign Role**.
4. Click **Send Invitations**. The toast "Invitations sent successfully" appears and the users are listed with status Pending.

To withdraw an invitation, open the user's **Actions** menu and choose **Cancel Invitation**.

## Used in these guides

- [Give a colleague access to Intelligent Document Processing Agent](../add-user.md) — Add or invite users to your organization and choose their roles.
