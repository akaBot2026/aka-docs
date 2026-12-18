---
title: "Get more quota"
description: "Limits, storage and expiry come from the company's Intelligent Document Processing Agent license, which is changed in the ScaleX portal."
id: extend
sidebar_label: "Get more quota"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Get more quota

Limits, storage and expiry come from the company's Intelligent Document Processing Agent license, which is changed in the ScaleX portal.

**When to use:**

- User gets Extraction quota exceeded or quota expired errors
- Uploads are blocked because the quota is not configured

## Before you start

- **[View quota and usage](./check-usage.md)** — See the plan's extraction pages, data storage and data retention, the expiry, and usage trends.

## Steps

1. Check the status, the meters, Remaining and Expires At on **Settings → Plan & Usage**.
2. Click **Change plan** to open the company's billing page in the ScaleX portal, and change or renew the plan there. If the button is not shown, or you cannot manage billing, ask your company's ScaleX administrator. Include the numbers you saw.
3. After the plan changes, click **Refresh** on **Plan & Usage** and check that the status is Active.
4. Retry any jobs that failed because of the quota.

Limits, storage, retention and expiry come from the plan; they cannot be edited in Intelligent Document Processing Agent. With **Storage Full**, deleting documents also frees space.

## Result

- [Quota is active](./check-usage.md#check-quota-is-active) — The company's plan is in force, not expired, and has pages and data storage left.
