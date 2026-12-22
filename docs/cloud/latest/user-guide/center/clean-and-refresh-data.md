---
id: clean-and-refresh-data
title: "Clean data and refresh data"
sidebar_label: "Clean data and refresh data"
sidebar_position: 21
description: "Count and clean old Center data, and refresh Center data when lists or search results are out of date."
displayed_sidebar: cloudSidebar
---

# Clean data and refresh data

Use **Clean Data** to remove old data from Center tables. Use **Refresh Data** to synchronize Center data when lists or search results do not match the current records.

## Before you start

- You need the Organization Unit Administrator or System Administrator role to use the Center administration tabs.

## Count the records of each table

1. In **Administration**, click the **Clean Data** tab ①.
2. Click **Count Total** ③ to count the records in each table.

   ![Clean Data tab: scope message and the Count Total button](/static/img/cloud/user-guide/3-21-clean-data.webp)

The list shows the **Table Name**, **Clean Status**, **Total Record**, **Last Clean Records**, **Last Clean**, **Last Clean By** and an execution summary of each table. The tables include `JOB`, `LOG`, `QUEUE_ITEM`, the audit tables and the trigger history.

:::warning
Clean deletes the data of the table in the current organizational unit. Only data in the current unit is cleaned. Audit records without a unit are kept ②.
:::

The **Clean Status** column shows the result of the last clean job of a table:

| Status | Meaning |
| --- | --- |
| **SUCCESSFUL** | The last cleanup finished without errors. |
| **SCHEDULED** | A recurring cleanup schedule is active for the table. |
| **CLEANING...** | A cleanup is running in the background. |
| **PENDING** | A cleanup is submitted and waits to run. |
| **FAULTED** | The cleanup ended with an error. |

## Clean a table

1. In the **Action** column of the table, click **⋯** and select **Clean**.
2. In the **Clean Data** dialog, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Table Name** | The table that you clean. It is filled in and you cannot change it. |
   | **Description** | Optional. A note about the reason for this cleanup. Maximum 512 characters. |
   | **All data will be cleaned except** | Required. The data that Center keeps. Select **Last 3 days**, **Last 7 days**, **Last 30 days**, **Last 90 days**, **Last 6 months**, **Last 12 months** or **Custom Date**. Center deletes the records that are older. |
   | **From Date** | Required when you select **Custom Date**. Center deletes the records that were created before this date. You cannot select a date in the future. |
   | **Cleaning Schedule** | Optional. Turn it on to repeat the cleanup automatically. The default is off, which runs the cleanup one time. |

3. Click **Save**. The cleanup runs in the background. The status of the table changes from **PENDING** to **CLEANING...** and then to **SUCCESSFUL**.

## Schedule a cleanup

1. Open the **Clean Data** dialog of the table and select what to keep in **All data will be cleaned except**.
2. Turn on **Cleaning Schedule**. The schedule fields appear.
3. Select the **Time Zone**.
4. In **Recurrence**, select **Once**, **Minutes**, **Hourly**, **Daily**, **Weekly**, **Monthly** or **Advanced**. **Advanced** accepts a Quartz Cron expression.
5. Enter the time settings that the selected recurrence asks for, for example the start time.
6. Click **Save**. The status of the table changes to **SCHEDULED**.

## View the clean history of a table

1. In the **Action** column of the table, click the eye icon.
2. Read the **Clean History** list. It shows the **Status**, **Clean at**, **Description**, **Data keep from**, **Clean Record**, **Duration** and **Clean by** of each cleanup.
3. To clean the table again, click **Clean**. To go back to the list, click **Back**.

## Refresh data

1. Click the **Refresh Data** tab ①.
2. In **Scope** ②, select the scope: **Current OU** or **Whole Tenant (All OUs)**.
3. In **Data Range** ③, select the range, from **Last 1 hour** to **All data (Full)**. The recommended range is **Last 24 hours (Recommended)**.
4. Refresh the data:
   - To refresh one item, click the refresh icon ④ in its row.
   - To refresh all items, click **Refresh All** ⑤.

   ![Refresh Data tab: scope, data range, refresh icon of a row and Refresh All](/static/img/cloud/user-guide/3-21-refresh-data.webp)

5. Follow the **Status**, **Progress / Details**, **Start time** and **End time** columns of the row. The status changes from **In Progress** to **Completed** when the refresh finishes.

## Related topics

- [Audit logs (Center)](./center-audit-logs.md)
