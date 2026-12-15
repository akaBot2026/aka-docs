---
title: "Control how long documents are kept"
description: "See how many days Intelligent Document Processing Agent keeps documents and results before deleting them automatically, and how to get that period changed."
id: set-retention
sidebar_label: "Control how long documents are kept"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Control how long documents are kept

**When to use:**

- User wants documents kept longer or deleted sooner
- User asks why old documents disappeared

The company's plan sets one data retention period for every pipeline. After it, finished jobs, documents and results are permanently deleted. See it under **Data retention** on **Settings → Plan & Usage**; only a plan change (by the ScaleX administrator) changes it. See [Data retention policy](../../reference/pipeline/retention.md).

## Ways to do this

- [View quota and usage](../quota/how-to/view-usage.md) — See the plan's extraction pages, data storage and data retention, the expiry, and usage trends.
- [Get more extraction quota](../quota/how-to/request-extension.md) — Change or renew the company's plan in ScaleX when pages or storage are used up, the plan is expiring, or no license is in force.

## Steps

### [View quota and usage](../quota/how-to/view-usage.md)

[View quota and usage](../quota/how-to/view-usage.md)

1. Open **Settings → Plan & Usage**.
2. Read the status badge and the plan name next to it, then the **Extraction pages** and **Data storage** meters (used and limit), and **Remaining**, **Data retention**, **Expires At** and **Days Remaining**.
3. Switch **Usage Trend** between Daily, Weekly and Monthly, and check **Usage by Pipeline** to see which pipelines use the most.

   ![Usage Trend card with the Daily, Weekly and Monthly switch highlighted (3) above the page usage chart](/static/img/scale-xtract/quota/usage-trend.webp)

4. Click **Refresh** to reload the numbers.

Statuses: Active, High Usage (80% or more used), Expiring Soon (7 days or fewer left), Limit Exceeded, Storage Full, Expired, No License and Not Configured. **Data storage** shows "No limit" when the plan sets none. The **Plan Usage** card at the bottom of the sidebar shows the same pages and storage meters.

### [Get more extraction quota](../quota/how-to/request-extension.md)

1. [View quota and usage](../quota/how-to/view-usage.md)
   1. Open **Settings → Plan & Usage**.
   2. Read the status badge and the plan name next to it, then the **Extraction pages** and **Data storage** meters (used and limit), and **Remaining**, **Data retention**, **Expires At** and **Days Remaining**.
   3. Switch **Usage Trend** between Daily, Weekly and Monthly, and check **Usage by Pipeline** to see which pipelines use the most.

      ![Usage Trend card with the Daily, Weekly and Monthly switch highlighted (3) above the page usage chart](/static/img/scale-xtract/quota/usage-trend.webp)

   4. Click **Refresh** to reload the numbers.

   Statuses: Active, High Usage (80% or more used), Expiring Soon (7 days or fewer left), Limit Exceeded, Storage Full, Expired, No License and Not Configured. **Data storage** shows "No limit" when the plan sets none. The **Plan Usage** card at the bottom of the sidebar shows the same pages and storage meters.
2. [Get more extraction quota](../quota/how-to/request-extension.md)
   1. Check the status, the meters, Remaining and Expires At on **Settings → Plan & Usage**.
   2. Click **Change plan** to open the company's billing page in the ScaleX portal, and change or renew the plan there. If the button is not shown, or you cannot manage billing, ask your company's ScaleX administrator. Include the numbers you saw.
   3. After the plan changes, click **Refresh** on **Plan & Usage** and check that the status is Active.
   4. Retry any jobs that failed because of the quota.

   Limits, storage, retention and expiry come from the plan; they cannot be edited in Intelligent Document Processing Agent. With **Storage Full**, deleting documents also frees space.
