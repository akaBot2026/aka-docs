---
id: users
title: "Users"
sidebar_label: "Users"
sidebar_position: 1
description: "Invite people to Akabot Cloud, give them roles in organizational units, and manage their access."
displayed_sidebar: cloudSidebar
---

# Users

Users are the people who sign in to Akabot Cloud. Their access comes from roles and organizational units. Use this page to invite new users and to change the roles of existing users.

## Before you start

- Who can do this: System Administrator.
- You need the work email of the person and the organizational unit where the person works.

## Open the Users page

1. In **Administration**, click **Accounts & groups** ①.
2. Click the **Users** tab ②.

   ![Users page: Accounts & groups menu and Users tab](/static/img/cloud/user-guide/2-1-users.webp)

## Find a user

1. On the **Users** tab, type a name or an email address in **Search**.
2. To narrow the list, use the **All statuses**, **All providers** and **Inactivity** filters.

## Import many users from a CSV file

Use this task to add many users at one time.

1. On the **Users** tab, click **Import CSV**.

   ![Users page with the Import CSV button](/static/img/cloud/user-guide/2-1-import-csv-button.webp)

2. Read the rule ①. The CSV file must have the columns **email**, **firstName** and **lastName**, with up to 200 rows.
3. To get a sample file, click **Download template** ②.
4. Click **Choose file** ③ and select your CSV file.
5. Click **Import** ④. The **Import** button is available after you choose a file.

   ![Import users from CSV dialog: file rule, Download template, Choose file and Import](/static/img/cloud/user-guide/2-1-import-csv.webp)

To invite many users with an Excel file, and to create an activation link for each user, see [Import users from an Excel file](./import-users-from-excel.md).

## Invite a new user

1. On the **Users** tab, click **Invite user**.

   ![Users page with the Invite user button](/static/img/cloud/user-guide/2-1-invite-button.webp)

2. In **Email** ①, type the email of the person. To invite several people, separate the emails with commas.
3. Keep **Send an invitation email** ② selected. The person receives an email with a sign-in link.
4. Click **Next** ③.

   ![Invite user dialog, step 1: email and invitation email option](/static/img/cloud/user-guide/2-1-invite-email.webp)

5. In **Organizational unit** ①, select the unit where the person works.
6. Select **Roles** ② to give a role directly, or select **Groups** to add the person to a group of the unit.
7. In the list ③, select the role. The default role is **Automation User**.
8. Optional: to give access in one more unit, click **+ Add unit** ④ and repeat steps 5 to 7.
9. Click **Next** ⑤.

   ![Invite user dialog, step 2: organizational unit, roles and groups](/static/img/cloud/user-guide/2-1-invite-unit-role.webp)

10. Check the summary ①. The **Service roles** column shows what the person gets in each service.
11. Click **Invite** ②.

    ![Invite user dialog, step 3: review and Invite button](/static/img/cloud/user-guide/2-1-invite-review.webp)

:::important
The invitation email is sent only when the mail server is set up. See [Email (SMTP)](./email-smtp.md).
:::

## Give an existing user a new role

Use this task when a person moves to a new team or needs more rights.

1. In the user list, click the eye icon of the person.

   ![User list with the eye icon of a user](/static/img/cloud/user-guide/2-1-user-eye.webp)

2. On the **Access** tab ①, check the current roles of the person.
3. Click **Grant access** ②.

   ![User details, Access tab with the Grant access button](/static/img/cloud/user-guide/2-1-user-access.webp)

4. Keep **Specific organizational units** ① selected.
5. Select the unit ②, for example **CS**.
6. Click **Next** ③.

   ![Grant access dialog, step 1: organizational unit](/static/img/cloud/user-guide/2-1-grant-unit.webp)

7. Select the role ①, for example **Automation Operator**.
8. Check **What this grants in services** ②. It shows the role that the person gets in Center.
9. Click **Next** ③.

   ![Grant access dialog, step 2: role and what it grants in services](/static/img/cloud/user-guide/2-1-grant-role.webp)

10. Check the summary ①.
11. Click **Grant 1 assignment** ②.

    ![Grant access dialog, step 3: review and Grant button](/static/img/cloud/user-guide/2-1-grant-review.webp)

    The new role appears on the **Access** tab of the user.

## Remove a role from a user

1. Open the user, as described in [Give an existing user a new role](#give-an-existing-user-a-new-role).
2. On the **Access** tab, click **⋯** in the row of the role.
3. Click **Revoke**.

## Understand inherited roles and group roles

- A role marked **· Inherited** comes from a parent unit. An Organizational Unit Administrator of a unit also manages all its sub-units.
- A role that a person gets from a group is changed on the group, not on the person. See [Groups](./groups.md).

## Related topics

- [Groups](./groups.md)
- [Organizational units](./organizational-units.md)
- [Manage access and roles](./manage-access-and-roles.md)
