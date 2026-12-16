---
title: "Usage and retention"
description: "Quota is counted in processed pages. Pages, data storage and retention are shown on the Plan & Usage page and in the Plan Usage card in the sidebar."
id: check-usage
sidebar_label: "Usage and retention"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Usage and retention

Quota is counted in processed pages. Pages, data storage and retention are shown on the Plan & Usage page and in the Plan Usage card in the sidebar.

**When to use:**

- User wants to know how many pages can still be processed
- User sees a quota warning in the header

## Steps

1. Open **Settings → Plan & Usage**.
2. Read the status badge and the plan name next to it, then the **Extraction pages** and **Data storage** meters (used and limit), and **Remaining**, **Data retention**, **Expires At** and **Days Remaining**.
3. Switch **Usage Trend** between Daily, Weekly and Monthly, and check **Usage by Pipeline** to see which pipelines use the most.  ![Usage Trend card with the Daily, Weekly and Monthly switch highlighted (3) above the page usage chart](/static/img/scale-xtract/quota/usage-trend.webp)
4. Click **Refresh** to reload the numbers.

Statuses: Active, High Usage (80% or more used), Expiring Soon (7 days or fewer left), Limit Exceeded, Storage Full, Expired, No License and Not Configured. **Data storage** shows "No limit" when the plan sets none. The **Plan Usage** card at the bottom of the sidebar shows the same pages and storage meters.

## Extraction quota

- Quota is counted in pages: every extracted page uses 1 unit. With Extract Signatures and Stamps on, each page with a signature or stamp uses 1 extra unit.
- New jobs are rejected (HTTP 403) unless the quota is active: QUOTA_NOT_CONFIGURED, QUOTA_EXCEEDED ("Extraction quota exceeded"), QUOTA_EXPIRED, QUOTA_LICENSE_INACTIVE ("The company has no Intelligent Document Processing Agent license in force: renew it in the ScaleX portal").
- Uploads are rejected with QUOTA_STORAGE_EXCEEDED when the plan's data storage is full or the file does not fit: "Data storage is full (…): delete documents or upgrade the plan".
- If the quota runs out while a job is processing, the job fails with "Extraction quota exceeded" or "Extraction quota expired".
- Pages, storage, retention and expiry come from the company's Intelligent Document Processing Agent license in ScaleX, not from Intelligent Document Processing Agent settings.

## Data retention

The company's plan sets one data retention period for every pipeline. After it, finished jobs, documents and results are permanently deleted. See it under **Data retention** on **Settings → Plan & Usage**; only a plan change (by the ScaleX administrator) changes it. See [Data retention policy](#data-retention-policy).

## Data retention policy

- Data retention is set by the company's plan (the Intelligent Document Processing Agent license in ScaleX), not per pipeline. Every pipeline uses the same number of days.
- See the current value under **Data retention** on **Settings → Plan & Usage**. Pipelines no longer have a Data Retention setting.
- The countdown starts when a job finishes (Completed, Failed, Cancelled, Timed Out or Upload Failed). After that, the job's documents, extracted fields, signature and seal images and execution data are permanently deleted and cannot be recovered.
- To keep data longer, ask the company's ScaleX administrator to change the plan (**Change plan** on Plan & Usage, when shown).
- Export or download anything you need to keep before the retention period ends.

## Check: Quota is active

**Check:** Open Settings → Plan & Usage. The status is Active, Expiring Soon or High Usage (not Limit Exceeded, Storage Full, Expired, No License or Not Configured), and Remaining is enough for the documents you plan to process.

The Plan Usage card in the sidebar shows the same meters.

![Plan & Usage card with the Active status badge highlighted next to the plan name, the Extraction pages and Data storage meters, and Remaining, Data retention, Expires At and Days Remaining; Change plan and Refresh at the top right](/static/img/scale-xtract/quota/quota-usage.webp)

## Related

- [Get more extraction quota](./extend.md) — Change or renew the company's plan in ScaleX when pages or storage are used up, the plan is expiring, or no license is in force.
