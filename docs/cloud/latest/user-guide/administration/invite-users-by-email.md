---
id: invite-users-by-email
title: "Invite users by email"
sidebar_label: "Invite users by email"
sidebar_position: 1.2
description: "Invite one user, a few users, or many users to Akabot Cloud. The system sends an invitation email to each user."
displayed_sidebar: cloudSidebar
---

# Invite users by email

Use this guide when the users can receive email from outside your company. The system sends an invitation email to each user. You do not need to send anything.

If the users cannot receive email from outside your company, see [Invite users with links](./invite-users-with-links.md).

## Before you start

- Your account has the **System Administrator** role.
- You have the company email address of each user.
- The organizational unit of each user already exists. See [Organizational units](./organizational-units.md).

:::important
The system sends the invitation email only when the mail server is set up in **Administration** → **Email**. See [Email (SMTP)](./email-smtp.md) or [Send emails with Google Workspace](./google-email-sender.md).
:::

### Decide between Role and Group

Each user gets access through a **Role** or a **Group**. Decide this before you invite. If you are not sure, use **Role**.

- When you invite one user or a few users, you select **Roles** or **Groups** in the **Access** step.
- When you invite many users, you enter **Role** or **Group** in the **Access Type** column of the Excel file.

| | Role | Group |
| --- | --- | --- |
| What the user receives | The role that you choose | All roles of the group that you choose |
| When to use | The user needs individual access | Many users do the same work |
| Where it applies | Only in the unit that you select (or enter in the file) | In every unit where the group has a role |
| Condition | None | The group exists in the unit. If the unit has no groups, use **Role** |

Roles that you can choose:

| Role | What the user can do |
| --- | --- |
| Organizational Unit Administrator | Manages users, groups, sub-units, and service access. This role also applies to all sub-units |
| Automation Developer | Builds, publishes, and tests automations |
| Automation Operator | Runs, schedules, and monitors automations |
| Automation User | Runs assigned processes |
| Viewer | Views operational data. Cannot make changes |

## Invite one user or a few users

### Step 1: Enter the email address

1. Go to **Administration** → **Accounts & groups**, and select the **Users** tab.
2. Select **Invite user**, the red button above the list.
3. In **Email** ①, enter the email address of the user. To invite more than one user, enter a comma between the addresses.
4. Under **How to invite**, select **Send invitation emails** ②. The user receives an email with a link to join Akabot Cloud.
5. Select **Next** ③.

   ![Step 1: Email address and method](/static/img/cloud/user-guide/2-1-invite-email.webp)

**You should see:** The **Invite user** window moves to the **Access** step. In this step, you select the organizational unit and the role.

### Step 2: Select what the user can do

1. In **Organizational unit** ①, select the organizational unit of the user.
2. Select **Roles** ② to give a role directly to the user, or select **Groups** to add the user to a group of the unit. If you are not sure, select **Roles**. See [Decide between Role and Group](#decide-between-role-and-group).
3. In the list ③, select the role or the group. The default role is **Automation User**.
4. Optional: If the user works in one more organizational unit, select **Add unit** ④, and then repeat actions 1 to 3 for that unit.
5. Select **Next** ⑤.

   ![Step 2: Organizational unit and role](/static/img/cloud/user-guide/2-1-invite-unit-role.webp)

**You should see:** The window moves to the **Review** step. In this step, you check the access before you invite.

### Step 3: Check and invite

1. Check the summary ①. The **Service roles** column shows what the user gets in each service. If something is wrong, select **Back**.
2. Select **Invite** ②.

   ![Step 3: Review](/static/img/cloud/user-guide/2-1-invite-review.webp)

**You should see:** The system sends the invitation email. The user is in the **Users** list with the **Pending sign-in** status.

:::note
If the message "already exists in this company" is shown, the user is already in the **Users** list. To give the user another role, select **View user** and follow [Give a role to an existing user](./users.md#give-a-role-to-an-existing-user). To send the invitation email again, select **Resend invitation**.
:::

The user now opens the email. Go to [The user signs in for the first time](#the-user-signs-in-for-the-first-time).

## Invite many users

Use an Excel file to invite many users at one time. The file must be in the **.xlsx** format and can have up to 1,000 rows.

### Step 1: Open Import and download the template

1. Go to **Administration** → **Accounts & groups** ①, and select the **Users** tab ②.
2. Select **⋮** ③, and then select **Import** ④.

   ![Step 1: Opening Import](/static/img/cloud/user-guide/2-1-import-open-import.webp)

   **You should see:** The **Invite users** window.

3. In the **Invite users** window, select **Download template** ①.

   ![Step 1: Downloading the template](/static/img/cloud/user-guide/2-1-import-download-template.webp)

**You should see:** The **users-import-template.xlsx** file in the download folder of your browser. You use this file in Step 2.

### Step 2: Enter the users in the template

#### 2-1. Find the codes of the organizational units

Each organizational unit has a code. The window shows the code of every unit.

1. In the **Invite users** window, select **Find full codes, groups and roles** ①.
2. Find the organizational unit of the user, and note the value in the **Full code** column ②, for example **AKABOT.SALES**.
3. Note the groups or roles that you want to use ③.

   ![Step 2-1: Codes, groups, and roles of each organizational unit](/static/img/cloud/user-guide/2-1-import-lookup.webp)

:::note
The **Roles** column shows only the roles that are already used in the unit. You can enter any of the five roles listed in [Decide between Role and Group](#decide-between-role-and-group), even if the role is not shown here.
:::

#### 2-2. Enter the users

1. Open the **users-import-template.xlsx** file. If Excel shows **PROTECTED VIEW**, select **Enable Editing**.
2. Do not change the header row ①.
3. Replace the two sample rows ② with your users. If you have only one user, delete the other sample row.

   ![Step 2-2: Template with the header row and sample rows](/static/img/cloud/user-guide/2-1-import-template.webp)

4. Enter each user in a separate row, as described in the following table.
5. Save the file in the **.xlsx** format.

| Column | What to enter | Example |
| --- | --- | --- |
| Email | Company email address of the user | nathan@akabot.cloud |
| First Name | Given name | Nathan |
| Last Name | Family name | Lee |
| Full code | Code from [2-1](#2-1-find-the-codes-of-the-organizational-units) | AKABOT.SALES |
| Access Type | **Role** or **Group**. Use only one type for each user | Role |
| Role or Group Names | Name of the role or the group. If you enter more than one name, put a semicolon (;) between the names | Automation Developer;Automation Operator |

The following figure shows a completed file. The header row is not changed ①. Nam Ngo works in two units, and therefore has two rows with the same email address ②. Nam Ngo still receives only one invitation.

![Step 2-2: Example of a completed file](/static/img/cloud/user-guide/2-1-import-completed-file.webp)

### Step 3: Upload the file

1. In the **Invite users** window, select the upload area ①, and then select your file. You can also drag the file into the area. If you closed the window, open it again as described in [Step 1](#step-1-open-import-and-download-the-template).
2. Check that the name of your file is shown in the upload area.
3. Select **Next** ②.

   ![Step 3: Selected file](/static/img/cloud/user-guide/2-1-import-upload.webp)

**You should see:** The window moves to the **Review** step, which lists your users.

### Step 4: Check the data and invite the users

1. On the **Ready to invite** tab ①, check the email address, the unit, and the role or group of each user.
2. Check that the **Invalid records** tab ② shows (0). If it shows another number, see [Correct errors in the file](#correct-errors-in-the-file).
3. Under **How to invite**, select **Send invitation emails** ③.
4. Select **Invite … users** ④. The button shows the number of users.

   ![Review step](/static/img/cloud/user-guide/2-1-import-review-email.webp)

**You should see:** The new users in the **Users** list with the **Pending sign-in** status ①. The system sends an invitation email to each user.

![Result after the invitation](/static/img/cloud/user-guide/2-1-import-result-email.webp)

:::note
The number of rows and the number of users can be different, because a user who works in more than one unit has more than one row. If a user is already in Akabot Cloud, the system only adds the new access.
:::

### Correct errors in the file

The **Review** step shows the errors of the file.

1. Select the **Invalid records** tab ①.
2. Read the cause of each error in the **Status** column ②. The **Row** column shows the row number in your Excel file.
3. Correct the rows in your Excel file, and save the file.
4. Select **Back**, and upload the file again ([Step 3](#step-3-upload-the-file)).

   ![Rows with errors](/static/img/cloud/user-guide/2-1-import-invalid.webp)

| Message | Cause | Solution |
| --- | --- | --- |
| No organizational unit has this code | The code is wrong, or the first part of the code is missing. Example: SALES instead of AKABOT.SALES | Copy the code from the **Full code** column ([Step 2-1](#2-1-find-the-codes-of-the-organizational-units)) |
| This organizational unit has no group with this name | The group name is wrong, or the group does not belong to this unit | Enter a group of this unit, or change **Access Type** to **Role** |
| There is no role with this name | The role name is wrong. Example: Developer instead of Automation Developer | Enter one of the roles listed in [Decide between Role and Group](#decide-between-role-and-group) |
| The file has no column: … | The header row was changed, or a column is missing | Download the template again, and enter the data again |

:::note
The system shows one error for each row. After you correct the error, the same row can show another error. If you select **Invite … users** before you correct the errors, the system invites only the users on the **Ready to invite** tab.
:::

## The user signs in for the first time

The user does these steps, not the System Administrator. You can copy the instructions and send them to the user.

The page that opens depends on whether single sign-on (SSO) is active for the email domain of the user. SSO means that users sign in to Akabot Cloud with the Google or Microsoft account of your company. You do not need to select anything. The system chooses the correct page.

| The user sees | When | What the user does first | How the user signs in later |
| --- | --- | --- | --- |
| **Join a company** | SSO is active | Accepts the invitation, and then signs in with Google or Microsoft | Google or Microsoft account of the company |
| **Activate your account** | SSO is not active | Sets a password, and then signs in | Company email address and password |

**If the page is Join a company**

1. If you are signed in to Akabot Cloud with another account, sign out.
2. In the invitation email, select **Join company** ①. The **Join a company** page opens.

   ![Invitation email](/static/img/cloud/user-guide/2-1-users-invitation-email.webp)

3. Select **Accept invitation** ①. The Akabot Cloud sign-in page opens.

   ![Join a company page](/static/img/cloud/user-guide/2-1-users-join-company.webp)

4. Select **Sign in with Google** ①. The Google page opens.

   ![Akabot Cloud sign-in page](/static/img/cloud/user-guide/2-1-users-signin-page.webp)

5. Sign in with your company Google account. Use the same email address that was invited.
6. If Google asks you to allow Akabot Cloud to access your name and email address, select **Continue** ①.

   ![Google page](/static/img/cloud/user-guide/2-1-users-google-page.webp)

**You should see:** The Akabot Cloud home page with your services. The sign-in is complete, and the user can start to work.

![Home page after the first sign-in](/static/img/cloud/user-guide/2-1-users-home-after-signin.webp)

:::note
If your company uses Microsoft for SSO, the button for Microsoft is shown on the sign-in page. Select that button instead.
:::

**If the page is Activate your account**

1. If you are signed in to Akabot Cloud with another account, sign out.
2. Open the link in the invitation email. The **Activate your account** page opens.
3. Select **Continue** ①.
4. Set a password.
5. Sign in with your company email address and the new password.

   ![Activate your account page](/static/img/cloud/user-guide/2-1-users-activate-account.webp)

**You should see:** The Akabot Cloud home page. The user can start to work.

:::note
If the message "You are already authenticated as different user" is shown, another account is signed in to Akabot Cloud in the same browser. Sign out of Akabot Cloud, and then open the link again. You can also open the link in a private window of the browser.
:::

## Check the result

The System Administrator does these steps to confirm that the user has access.

1. Go to **Administration** → **Accounts & groups**, and select the **Users** tab.
2. Select the user. The details page opens.
3. Check that the status next to the name is **Active** ①.
4. Check that the status of the link is **Used** ②.
5. Check **Sign-in source** ③. The value is **Google account (single sign-on)** if the user signed in with Google, or **Akabot account** if SSO is not active.
6. On the **Access** tab, check the role and the organizational unit ④.

   ![User who signed in with Google](/static/img/cloud/user-guide/2-1-users-user-details-google.webp)

**You should see:** All values as in the figure. The invitation is complete.

If the status is still **Pending sign-in**, the user has not signed in yet. Ask the user to complete [The user signs in for the first time](#the-user-signs-in-for-the-first-time), or see [Fix a problem with an invitation](#fix-a-problem-with-an-invitation).

## Fix a problem with an invitation

- **The user did not receive the invitation email.** On the details page of the user, select **⋯** next to **Back**, and then select **Resend invitation**.
- **You want to cancel the invitation.** Select **⋯** next to **Back**, and then select **Delete**. **Delete** removes the invitation and all roles of the user.

For other problems, for example a link that has expired, see [Fix a problem with a link](./invite-users-with-links.md#fix-a-problem-with-a-link).

## Support

If you cannot solve the problem, contact support@akabot.com. Send a screenshot, the time of the error, and the email address of the user.

## Related topics

- [Invite users with links](./invite-users-with-links.md)
- [Users](./users.md)
- [Groups](./groups.md)
- [Organizational units](./organizational-units.md)
