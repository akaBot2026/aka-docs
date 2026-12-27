---
id: import-users-from-excel
title: "Import users from an Excel file"
sidebar_label: "Import users from Excel"
sidebar_position: 1.5
description: "Invite many users to Akabot Cloud at one time with an Excel file, and create an activation link for each user when users cannot receive email from outside your company."
displayed_sidebar: cloudSidebar
---

# Import users from an Excel file

Use this task to invite many users to Akabot Cloud at one time. You prepare one Excel file with the users and their access, and then upload it. With the **Generate invitation links** option, the system creates an individual activation link for each user instead of sending an invitation email. Use this option when users cannot receive email from outside your company.

| Phase | Performed by | Steps |
| --- | --- | --- |
| Prepare the import file | Administrator | Steps 1 and 2 |
| Import users and create links | Administrator | Steps 3 and 4 |
| Send the links | Administrator | Step 5 |
| Activate the account | Invited user | Step 6 |
| Verify the result | Administrator | Step 7 |

## Limits

| Item | Value |
| --- | --- |
| File format | Excel (.xlsx) |
| Maximum number of rows | 1,000 rows per file |
| Activation link validity | 3 days from creation |

## Before you start

- Your account has the **System Administrator** role.
- The email domain of the users has the **VERIFIED** status. To check, go to **Administration** → **Security** → **Single sign-on** and review the **Verified domains** list ①.

  ![Domain status in the Verified domains list](/static/img/cloud/user-guide/2-1-import-excel-verified-domains.webp)

  If the domain is not verified, follow [Step 1: Verify your email domain](./google-single-sign-on.md#step-1-verify-your-email-domain) in [Set up single sign-on with Google Workspace](./google-single-sign-on.md). You need permission to edit the DNS records of the domain. Verify each domain separately, including subdomains such as **jp.company.com**.
- The units that the users need access to already exist. See [Organizational units](./organizational-units.md).

## Step 1: Download the template

1. Go to **Administration** → **Accounts & groups** ① and select the **Users** tab.
2. Select the **⋮** icon ②, and then select **Import** ③. The **Invite users** dialog opens.

   ![Opening Import from the Users page](/static/img/cloud/user-guide/2-1-import-excel-open-import.webp)

3. Select **Download template** ①. Your browser downloads the **users-import-template.xlsx** file.

   ![Downloading the template from the Invite users dialog](/static/img/cloud/user-guide/2-1-import-excel-download-template.webp)

## Step 2: Complete the template

Enter the users and their access in the template. First, find the full code of each unit and the groups and roles that you can use.

### Find the full code, groups, and roles of each unit

1. In the **Invite users** dialog, select **Find full codes, groups and roles** ①.
2. Find the unit that the user needs access to, and note the value in the **Full code** column ②.
3. Note the groups and roles that you want to use for the unit ③.

   ![Lookup table for full codes, groups, and roles](/static/img/cloud/user-guide/2-1-import-excel-lookup.webp)

| Column | Content |
| --- | --- |
| Organizational unit | Name of the unit |
| Full code | Complete code of the unit. Use this value in the **Full code** column of the import file |
| Groups | Groups that belong to the unit. **No groups yet**: the unit has no groups. Use the **Role** access type |
| Roles | Roles already assigned in the unit. **No roles yet**: no roles have been assigned. You can still assign roles during import |

### Choose the access type

Each user is granted access to one or more units. The **Access Type** column in the import file defines how.

| | Access Type: **Role** | Access Type: **Group** |
| --- | --- | --- |
| How access is granted | The role is assigned directly to the user | The user becomes a member of the group and receives its roles |
| When to use | The user needs individual access | Several users perform the same work |
| Where access applies | The unit specified in the file | Every unit where the group has a role |
| Changing access later | Change each user individually | Change the group. The change applies to all members |

Roles available for import: **Organizational Unit Administrator**, **Automation Developer**, **Automation Operator**, **Automation User**, and **Viewer**. A role applies to the unit where it is assigned. The **Organizational Unit Administrator** role also applies to all sub-units. For a description of each role, go to **Administration** → **Manage access** → **Roles**.

### Enter the users

1. Open the **users-import-template.xlsx** file. If Excel shows **Protected View**, select **Enable Editing**.
2. Keep the header row unchanged ①.
3. Replace the sample data in rows 2 and 3 ② with the data of your users. Delete each sample row that you do not replace.
4. Enter each user on a separate row, as described in the following table.
5. Save the file in **.xlsx** format.

   ![Header row and sample data in the template](/static/img/cloud/user-guide/2-1-import-excel-template.webp)

| Column | Description | Example |
| --- | --- | --- |
| Email | Company email address of the user, in a verified domain | an.nguyen@akabot.cloud |
| First Name | Given name | An |
| Last Name | Family name | Nguyen |
| Full code | Complete code of the unit, starting from the top-level unit and separated by dots | AKABOT.PRODUCT |
| Access Type | **Role** or **Group**. Each user can have only one type in the file | Role |
| Role or Group Names | Names of the roles or groups that match the access type. Separate multiple names with semicolons | Automation Developer;Automation Operator |

**Users in multiple units:** Add one row for each unit and use the same email address. The user still receives only one activation link.

Example of a completed file:

| Email | First Name | Last Name | Full code | Access Type | Role or Group Names |
| --- | --- | --- | --- | --- | --- |
| binh.tran@akabot.cloud | Binh | Tran | AKABOT | Group | Developers |
| ha.vu@akabot.cloud | Ha | Vu | AKABOT.CS | Role | Automation User |
| minh.dang@akabot.cloud | Minh | Dang | AKABOT.PRODUCT | Role | Automation Developer;Automation Operator |
| nam.ngo@akabot.cloud | Nam | Ngo | AKABOT.PRODUCT | Role | Automation Developer |
| nam.ngo@akabot.cloud | Nam | Ngo | AKABOT.SALES | Role | Automation User |

## Step 3: Upload the file

1. In the **Invite users** dialog, select the upload area ① and choose your file, or drag the file into the area. If you closed the dialog, open it again as described in [Step 1](#step-1-download-the-template).
2. Confirm that the file name appears in the upload area.
3. Select **Next** ②. The system validates the data and opens the **Review** step.

   ![Selected file in the Invite users dialog](/static/img/cloud/user-guide/2-1-import-excel-upload.webp)

## Step 4: Review the data and create links

1. On the **Ready to invite** tab ①, review the email address, unit, and access of each user.
2. Confirm that the **Invalid records** tab ② contains no records. To correct errors, see [Troubleshooting](#troubleshooting).
3. Under **How to invite**, select **Generate invitation links** ③.
4. Select **Invite … users** ④. The button shows the number of users to be invited.

   ![Review step with the Generate invitation links option](/static/img/cloud/user-guide/2-1-import-excel-review.webp)

:::note
The system processes only valid rows and skips the rows on the **Invalid records** tab. For users who already have an account, the system adds only the missing access and does not create a new link.
:::

**Result:** Your browser downloads the **activation-links.xlsx** file, and the system shows a success message ①. The new users appear in the **Users** list with the **Pending sign-in** status ②.

![Result after the links are created](/static/img/cloud/user-guide/2-1-import-excel-result.webp)

:::important
The system does not store these links. Save the **activation-links.xlsx** file in a secure location before you continue.
:::

## Step 5: Send the links to users

1. Open the **activation-links.xlsx** file.
2. Find the email address of the user ① and copy the corresponding link ②.
3. Send the link to the user through your company's internal communication channel, and inform the user that the link is valid for 3 days.

   ![Email addresses and activation links in the activation-links.xlsx file](/static/img/cloud/user-guide/2-1-import-excel-links-file.webp)

:::important
Anyone who opens a link can set the password for that account. Send each link only to the owner of the email address.
:::

## Step 6: Activate the account

The invited user completes the following steps.

1. Open the activation link in a web browser.
2. On the **Activate your account** page, select **Continue** ①.
3. Set a password.
4. Sign in to Akabot Cloud with the company email address and the new password.

   ![Activate your account page](/static/img/cloud/user-guide/2-1-import-excel-activate.webp)

:::note
Before you open the link, sign out of any other Akabot Cloud account in the same browser.
:::

## Step 7: Verify the result

1. Go to **Administration** → **Accounts & groups** → **Users**.
2. Check the **Status** column ①. A user who has not activated the account has the **Pending sign-in** status and the expiration date of the link. A user who has activated the account has the **Active** status.

   ![User status and link expiration in the Users list](/static/img/cloud/user-guide/2-1-import-excel-user-status.webp)

3. Select a user name to open the details page.
4. Check the expiration date under **Activation link** ① and the granted access on the **Access** tab ②. In the **Granted through** column, **Direct** means that the role is assigned to the user. A group name means that the role comes from that group.

   ![User with roles assigned directly in two units](/static/img/cloud/user-guide/2-1-import-excel-user-details.webp)

## Manage invitations and access

| Situation | Action |
| --- | --- |
| A link has expired, or the link file is lost | In the **Users** list, select **⋯** → **Delete** for the user with the **Pending sign-in** status, and then import the user again to create a new link |
| A link was sent to the wrong person | Do the action above immediately. If the account is already **Active**, select **Deactivate** and contact Akabot support |
| Add a role | On the user details page, select the **Access** tab → **Grant access** |
| Remove a directly assigned role | On the **Access** tab, select **⋯** → **Revoke** for the role |
| Change a role granted through a group | Change the role on the group. The change applies to all members |

:::note
**Delete** removes the invitation and all access granted to that user.
:::

## Troubleshooting

The **Invalid records** tab ① lists the rows that are not valid. The **Status** column ② shows the cause. The system shows one error per row at a time. After you correct the file, select **Back** and upload the file again.

![Invalid rows and the cause of each error](/static/img/cloud/user-guide/2-1-import-excel-invalid.webp)

| Message | Cause | Solution |
| --- | --- | --- |
| No organizational unit has this full code | The full code is incorrect or does not include the parent unit code | Copy the full code from the lookup table in [Step 2](#find-the-full-code-groups-and-roles-of-each-unit) |
| This organizational unit has no group with this name | The group name is incorrect, or the group does not belong to the specified unit | Use a group listed for that unit, or change the access type to **Role** |
| There is no role with this name | The role name is incorrect | Use one of the roles listed in [Choose the access type](#choose-the-access-type) |
| The file has no column: … | The header row was changed, or a column is missing | Download the template again and re-enter the data |
| A link cannot be used for this email domain | The email domain does not meet the requirements for creating links | Check that the domain has the **VERIFIED** status. If the error persists, contact Akabot support |

## Support

Contact support@akabot.com and provide a screenshot, the time of the error, and the email address of the affected user. Do not include activation links.

## Related topics

- [Users](./users.md)
- [Groups](./groups.md)
- [Organizational units](./organizational-units.md)
- [Set up single sign-on with Google Workspace](./google-single-sign-on.md)
