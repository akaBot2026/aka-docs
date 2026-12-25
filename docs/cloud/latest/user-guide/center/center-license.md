---
id: center-license
title: "License (Center)"
sidebar_label: "License (Center)"
sidebar_position: 14
description: "Check the license status of your unit, follow license use on the dashboard, and review the license settings in Center."
displayed_sidebar: cloudSidebar
---

# License (Center)

The **License** page shows how Center uses the licenses of your organizational unit. Use it to check the license status, follow license use on the dashboard, and review the license settings.

The page has five tabs: **Licenses**, **Dashboard**, **Held now**, **Events** and **Settings**.

## Check the license status

1. In the left menu of Center, click **License**.
2. Click the **Licenses** tab ①.
3. Read the license status of your unit ②.

   ![License page with the Licenses tab selected and the license status of the unit](/static/img/cloud/user-guide/3-14-center-license.webp)

:::note
If the status shows "The Portal has not allocated a license to this organizational unit.", ask your administrator to give license quota to the unit. See [Licenses](../administration/licenses.md).
:::

## View the license dashboard

The dashboard shows what is in use now, its history, and what needs your attention. It shows the organizational units you can see.

1. Click the **Dashboard** tab ①.
2. Select the time range ②: **1 hour**, **6 hours**, **24 hours**, **7 days** or **30 days**.
3. Read the **Agents** summary ③. It shows the total number of agents and how many are online and offline.
4. Read the attention counters ④.

   ![License dashboard: time range, Agents summary and attention counters](/static/img/cloud/user-guide/3-14-license-dashboard.webp)

The attention counters show these items:

- Requests refused in the selected period.
- Jobs waiting for a license.
- Invalid Windows passwords in the selected period.
- Named User pool full in the selected period.
- Machines that look cloned.

When no item needs action, the page shows "Nothing needs your attention."

## Review the license settings

The **Settings** tab holds the license rules of your tenant. Leave a number box empty to use the server value shown in it.

1. Click the **Settings** tab ①.
2. Set the idle time and offline grace periods ② in the following boxes.

   | Field | Description |
   | --- | --- |
   | Idle time before a Studio can be taken over (minutes) | A number from 1 to 1440. It is also the time after which a Node-Locked machine counts as idle. |
   | Offline grace, Concurrent (hours) | Offline grace period for Concurrent licenses. |
   | Offline grace, Unattended (hours) | Offline grace period for Unattended licenses. |
   | Offline grace, Attended (hours) | Offline grace period for Attended licenses. |
   | Offline grace, Named User (hours) | Offline grace period for Named User licenses. |

3. In **Lowest Agent version** and **Lowest Studio version** ③, enter the version numbers.
4. Select the sign-in options for agents ④.

   | Option | Description |
   | --- | --- |
   | Allow sign-in with a robot key from older Agents | Turn it off when every Agent runs the new protocol. Old sign-in is then refused. |
   | A Named User may take the right over from another machine | The other machine goes to Standby. |
   | License protocol v2 | Selected on the example screen. |

   ![License settings: idle time, offline grace periods, lowest versions and sign-in options](/static/img/cloud/user-guide/3-14-license-settings.webp)
