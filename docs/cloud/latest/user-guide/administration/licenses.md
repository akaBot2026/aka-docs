---
id: licenses
title: "Licenses"
sidebar_label: "Licenses"
sidebar_position: 6
description: "View the license of your company and allocate Agent and Studio quota to organizational units."
displayed_sidebar: cloudSidebar
---

# Licenses

The **Licenses** page shows the active license of your company. Use it to see how many machines are activated for **Agent** and **Studio**, and to give license quota to organizational units.

:::note
The Akabot team activates the license for your company. You do not need to enter a license key.
:::

## See the license

1. In **Administration**, click **Licenses**.
2. Check the license card. It shows:
   - ② The license key. Click the eye icon to show it, or the copy icon to copy it.
   - ③ The **Expiry date**.
   - ④ The machines activated for **Agent** and **Studio**, and the number of free licenses.
3. To see the details, click the arrow ①.

   ![Licenses page: license card with key, expiry date and usage](/static/img/cloud/user-guide/2-6-licenses.webp)

   The expanded card shows the following:

   | Item | Description |
   | --- | --- |
   | Validity period ① | The period in which the license is valid. |
   | **Allocated organizational units** ② | The quota of each unit and its unit license key. |
   | **⋯** ③ | Changes or removes the quota of a unit. |
   | **Total / quota** ④ | Allocated and unallocated licenses. |

   ![License card expanded: allocated organizational units and quota](/static/img/cloud/user-guide/2-6-license-expanded.webp)

## Give license quota to a unit

1. On the **Licenses** page, click **Manage allocation** ⑤.
2. Check **License** ①.
3. In **Organizational unit** ②, select the unit.
4. In **Agent quota** ③ and **Studio quota** ④, type the number of licenses.
5. Click **Save** ⑤.

   ![Assign quota dialog: license, unit, Agent quota and Studio quota](/static/img/cloud/user-guide/2-6-assign-quota.webp)

## Change or remove the quota of a unit

1. Expand the license card. In the row of the unit, click **⋯** ①.
2. Click **Edit quota** ② to change the numbers, or **Remove** ③ to take back all licenses.

   ![Unit row menu with Edit quota and Remove](/static/img/cloud/user-guide/2-6-license-row-menu.webp)

3. In **Edit quota**, change **Agent quota** ① and **Studio quota** ②. To remove the quota, type 0.
4. Click **Save** ③.

   ![Edit quota dialog](/static/img/cloud/user-guide/2-6-edit-quota.webp)

## See the licenses of your unit

When the scope is a unit, the page shows the usage in your unit ②. See [Change the organizational unit (scope)](../getting-started/change-organizational-unit.md).

![Licenses page in unit scope: usage of the unit](/static/img/cloud/user-guide/2-6-licenses-ou.webp)

## Related topics

- [Organizational units](./organizational-units.md)
