---
title: "Monitoring dashboard"
description: "The dashboard shows processing metrics for all pipelines or for one pipeline."
id: view-dashboard
sidebar_label: "Monitoring dashboard"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Monitoring dashboard

The dashboard shows processing metrics for all pipelines or for one pipeline.

**When to use:**

- User wants an overview of document processing over a period
- User wants to know the review backlog

## Steps

1. In the sidebar, open **Dashboard → Overview** for all pipelines, or a pipeline under **By Pipeline**.
2. Pick **Last 7 Days** or **Last 30 Days** (the default).
3. For a custom range, choose **Submitted by** if needed, pick the start and end days in **Date Range**, choose **Group by** (**Hour**, **Day** or **Month**), and click **Filter**. **Clear Filter** resets the fields.  ![Dashboard filters: Date Range and Group by fields and the Filter button highlighted (3), above the Total Imported, Review Pending, Successfully Processed, Avg Processing Time and Quota Usage cards](/static/img/scale-xtract/monitoring/dashboard-filters.webp)
4. Read the cards: **Total Imported**, **Review Pending**, **Successfully Processed**, **Avg Processing Time** and **Quota Usage**.
5. When a single pipeline is selected, click **Open Documents** on Review Pending to go to its documents.
6. Click **Refresh** to reload.

## Dashboard date range

- Group by Hour: up to 31 days. Group by Day or Month: up to 12 months (366 days). Otherwise: "Choose a valid range: up to 31 days for Hour, or 12 months (366 days) for Day/Month."
- The Date Range runs from its start day to its end day, and the end day is included.
- Statistics are updated in the background and can lag slightly behind the live document list. History before tracking started is not available.
- Review Pending always shows the current backlog and ignores the date range.
