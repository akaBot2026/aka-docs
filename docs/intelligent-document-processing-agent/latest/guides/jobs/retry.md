---
title: "Retry a failed job"
description: "Process a failed or timed-out document again without uploading it again."
id: retry
sidebar_label: "Retry a failed job"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Retry a failed job

**When to use:**

- A job failed or timed out and the cause is fixed

Failed and timed-out jobs can be retried from the Jobs list.

## Ways to do this

- [Retry a failed job](how-to/retry.md) — Run a Failed or Timed Out job again from the Jobs list.

## Before you start

- **[When a job can be retried or cancelled](../../reference/jobs/action-rules.md)**\
  Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.
- **[Extraction quota](../../reference/quota/extraction-quota.md)**\
  Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.

## Steps

1. [Find a job and its status](how-to/find-job.md)
   1. Open **Monitoring → Jobs**.
   2. Type a job ID or document name in **Search by Job ID or Document name...**.

      ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

   3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
   4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
   5. Click **Refresh** to update statuses.

   Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.
2. [Retry a failed job](how-to/retry.md)
   1. Check the **Error Message** first and fix the cause if it is on your side (for example quota or the model API key).
   2. Click the row's actions button (⋯) and choose **Retry**.

      ![Jobs table with the Actions menu of a Failed job open and Retry highlighted above Delete](/static/img/scale-xtract/jobs/retry-menu.webp)

   3. The toast "Job queued for retry." appears and the status changes to Processing.

## Troubleshooting

### [Retry a failed job](how-to/retry.md)

- Retry is missing: the job is not Failed or Timed Out. See [When a job can be retried or cancelled](../../reference/jobs/action-rules.md).
- "Could not retry the Job.": you may lack the jobs.retry permission.
