---
title: "View processing metrics"
description: "Open the dashboard to see imported, pending, processed documents, processing time and quota usage for a date range."
id: view-dashboard
sidebar_label: "View processing metrics"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# View processing metrics

**Required permissions:** `dashboard.view`, `pipeline.view`, `document.view`, `quota.read`

## Before you start

- **[Dashboard date range limits](../../../reference/monitoring/dashboard-range.md)**\
  Dashboard ranges can span up to 31 days when grouped by hour and up to 366 days when grouped by day or month.

## Steps

1. In the sidebar, open **Dashboard → Overview** for all pipelines, or a pipeline under **By Pipeline**.
2. Pick **Last 7 Days** or **Last 30 Days** (the default).
3. For a custom range, choose **Submitted by** if needed, pick the start and end days in **Date Range**, choose **Group by** (**Hour**, **Day** or **Month**), and click **Filter**. **Clear Filter** resets the fields.

   ![Dashboard filters: Date Range and Group by fields and the Filter button highlighted (3), above the Total Imported, Review Pending, Successfully Processed, Avg Processing Time and Quota Usage cards](/static/img/scale-xtract/monitoring/dashboard-filters.webp)

4. Read the cards: **Total Imported**, **Review Pending**, **Successfully Processed**, **Avg Processing Time** and **Quota Usage**.
5. When a single pipeline is selected, click **Open Documents** on Review Pending to go to its documents.
6. Click **Refresh** to reload.

## Used in these guides

- [See processing statistics](../view-dashboard.md) — Check how many documents were imported, processed and are waiting for review, plus processing time and quota usage.
