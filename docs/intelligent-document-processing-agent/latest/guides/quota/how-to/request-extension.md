---
title: "Get more extraction quota"
description: "Change or renew the company's plan in ScaleX when pages or storage are used up, the plan is expiring, or no license is in force."
id: request-extension
sidebar_label: "Get more extraction quota"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Get more extraction quota

## Steps

1. Check the status, the meters, Remaining and Expires At on **Settings → Plan & Usage**.
2. Click **Change plan** to open the company's billing page in the ScaleX portal, and change or renew the plan there. If the button is not shown, or you cannot manage billing, ask your company's ScaleX administrator. Include the numbers you saw.
3. After the plan changes, click **Refresh** on **Plan & Usage** and check that the status is Active.
4. Retry any jobs that failed because of the quota.

Limits, storage, retention and expiry come from the plan; they cannot be edited in Intelligent Document Processing Agent. With **Storage Full**, deleting documents also frees space.

## Prerequisites to check

- [View quota and usage](view-usage.md) — See the plan's extraction pages, data storage and data retention, the expiry, and usage trends.

## Result

- [Quota is active](../../../troubleshooting/quota/active.md) — The company's plan is in force, not expired, and has pages and data storage left.

## Used in these guides

- [Control how long documents are kept](../../pipeline/set-retention.md) — See how many days Intelligent Document Processing Agent keeps documents and results before deleting them automatically, and how to get that period changed.
- [Get more extraction quota](../extend.md) — Change or renew the company's plan when pages or storage are used up, the plan is expiring, or no license is in force.
