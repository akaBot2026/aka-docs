---
title: "View quota and usage"
description: "See the plan's extraction pages, data storage and data retention, the expiry, and usage trends."
id: view-usage
sidebar_label: "View quota and usage"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# View quota and usage

**Required permissions:** `quota.read`

## Steps

1. Open **Settings → Plan & Usage**.
2. Read the status badge and the plan name next to it, then the **Extraction pages** and **Data storage** meters (used and limit), and **Remaining**, **Data retention**, **Expires At** and **Days Remaining**.
3. Switch **Usage Trend** between Daily, Weekly and Monthly, and check **Usage by Pipeline** to see which pipelines use the most.

   ![Usage Trend card with the Daily, Weekly and Monthly switch highlighted (3) above the page usage chart](/static/img/scale-xtract/quota/usage-trend.webp)

4. Click **Refresh** to reload the numbers.

Statuses: Active, High Usage (80% or more used), Expiring Soon (7 days or fewer left), Limit Exceeded, Storage Full, Expired, No License and Not Configured. **Data storage** shows "No limit" when the plan sets none. The **Plan Usage** card at the bottom of the sidebar shows the same pages and storage meters.

## Used in these guides

- [Control how long documents are kept](../../pipeline/set-retention.md) — See how many days Intelligent Document Processing Agent keeps documents and results before deleting them automatically, and how to get that period changed.
- [Check how much quota is left](../check-usage.md) — See the plan's extraction pages, data storage, data retention, remaining pages and expiry date.
- [Get more extraction quota](request-extension.md) — Change or renew the company's plan in ScaleX when pages or storage are used up, the plan is expiring, or no license is in force.
