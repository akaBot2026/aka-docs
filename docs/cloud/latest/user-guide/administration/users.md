---
id: users
title: "Users"
sidebar_label: "Users"
sidebar_position: 1
description: "Find users, invite users to Akabot Cloud, and change the roles of existing users."
displayed_sidebar: cloudSidebar
---

# Users

This page explains how to find users, how to invite users to Akabot Cloud, and how to change what each user can do.

## What do you want to do?

| Task | Go to |
| --- | --- |
| Find a user or check the status of a user | [Find a user](#find-a-user) |
| Invite users by email | [Invite users by email](./invite-users-by-email.md) |
| Invite users with links | [Invite users with links](./invite-users-with-links.md) |
| Invite many users with an Excel file | [By email](./invite-users-by-email.md#invite-many-users) or [with links](./invite-users-with-links.md#invite-many-users) |
| Send a new link, or cancel an invitation | [Fix a problem with an invitation](#fix-a-problem-with-an-invitation) |
| Give a user one more role | [Give a role to an existing user](#give-a-role-to-an-existing-user) |
| Take a role away from a user | [Remove a role from a user](#remove-a-role-from-a-user) |

## Before you start

- Your account has the **System Administrator** role.
- The organizational unit of the user already exists. See [Organizational units](./organizational-units.md).

## Open the Users page

1. Go to **Administration** → **Accounts & groups** ①.
2. Select the **Users** tab ②.

   ![Users page](/static/img/cloud/user-guide/2-1-users-users-page.webp)

**You should see:** A list of all users.

## Find a user

1. In **Search** ①, enter a name or an email address.
2. Optional: Use the filters ② to show fewer users.
3. Select **Search** ③.

   ![Search and filters](/static/img/cloud/user-guide/2-1-users-search-filters.webp)

The **Status** column shows whether the user has signed in.

| Status | Meaning |
| --- | --- |
| Pending sign-in | The user is invited but has not signed in yet. If you created a link, the expiration date is shown below the status |
| Active | The user has signed in and can use Akabot Cloud |

## Invite a user

Choose how the users receive the invitation. Each guide covers one user, a few users, and many users.

| If | Select this method | Go to |
| --- | --- | --- |
| The users can receive email from outside your company | **Send invitation emails** | [Invite users by email](./invite-users-by-email.md) |
| The users cannot receive email from outside your company | **Generate invitation links** | [Invite users with links](./invite-users-with-links.md) |

## Fix a problem with an invitation

The action depends on the method that you used to invite the user.

| If you invited the user | Go to |
| --- | --- |
| By email | [Fix a problem with an invitation](./invite-users-by-email.md#fix-a-problem-with-an-invitation) in Invite users by email |
| With a link | [Fix a problem with a link](./invite-users-with-links.md#fix-a-problem-with-a-link) in Invite users with links |

## Give a role to an existing user

Use these steps when a user moves to another organizational unit or needs to do more. The current roles of the user do not change.

### Step 1: Open the roles of the user

1. In the **Users** list, select the user. The details page opens.
2. On the **Access** tab ①, check the roles that the user already has.
3. Select **Grant access** ②.

   ![Access tab of a user](/static/img/cloud/user-guide/2-1-users-access-tab.webp)

### Step 2: Select the organizational unit

1. Keep **Specific organizational units** selected ①.
2. Select the organizational unit ②, for example **Customer Support**.
3. Select **Next** ③.

   ![Organizational unit for the new role](/static/img/cloud/user-guide/2-1-users-grant-unit.webp)

### Step 3: Select the role

1. Select the role ①, for example **Automation Operator**. The **Description** column explains each role.
2. Check the table ②. It shows what the user receives in each service.
3. Select **Next** ③.

   ![New role](/static/img/cloud/user-guide/2-1-users-grant-role.webp)

### Step 4: Check and grant

1. Check the user, the role, and the organizational unit ①.
2. Select **Grant 1 assignment** ②. The number shows how many roles you give.

   ![Review of the new role](/static/img/cloud/user-guide/2-1-users-grant-review.webp)

**You should see:** The new role on the **Access** tab of the user.

:::note
Only the **Organizational Unit Administrator** role also applies to all sub-units. Other roles apply only to the unit that you select.
:::

## Remove a role from a user

1. In the **Users** list, select the user. The details page opens.
2. On the **Access** tab, find the role and check the **Granted through** column.
3. If the value is **Direct**, select **⋯** ① and then select **Revoke** ②.
4. If the value is the name of a group, change the role on the group. The change applies to all members of the group. See [Groups](./groups.md).

   ![Removing a role](/static/img/cloud/user-guide/2-1-users-revoke-role.webp)

## Terms used on this page

| Term | Meaning |
| --- | --- |
| Organizational unit | A company or a department in Akabot Cloud, for example Sales |
| Role | What a user can do in an organizational unit, for example Automation User |
| Group | A set of users who receive the same roles |
| Single sign-on (SSO) | Users sign in to Akabot Cloud with the Google or Microsoft account of your company |
| Join link | The link for a user when SSO is active |
| Activation link | The link for a user when SSO is not active |

## Support

If you cannot solve the problem, contact support@akabot.com. Send a screenshot, the time of the error, and the email address of the user. Do not send invitation links.

## Related topics

- [Invite users by email](./invite-users-by-email.md)
- [Invite users with links](./invite-users-with-links.md)
- [Groups](./groups.md)
- [Organizational units](./organizational-units.md)
- [Manage access and roles](./manage-access-and-roles.md)
- [Set up single sign-on with Google Workspace](./google-single-sign-on.md)
