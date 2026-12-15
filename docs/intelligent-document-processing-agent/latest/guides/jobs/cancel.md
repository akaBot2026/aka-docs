---
title: "Stop a job that is processing"
description: "Cancel an extraction job that is still uploading or processing."
id: cancel
sidebar_label: "Stop a job that is processing"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Stop a job that is processing

**When to use:**

- User uploaded a document by mistake and it is still processing

Cancelling stops processing and marks the job and document as Cancelled.

## Ways to do this

- [Cancel a running job](how-to/cancel.md) — Stop a job that is still uploading or processing.

## Before you start

- **[When a job can be retried or cancelled](../../reference/jobs/action-rules.md)**\
  Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.

## Steps

1. [Find a job and its status](how-to/find-job.md)
   1. Open **Monitoring → Jobs**.
   2. Type a job ID or document name in **Search by Job ID or Document name...**.

      ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

   3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
   4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
   5. Click **Refresh** to update statuses.

   Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.
2. [Cancel a running job](how-to/cancel.md)
   1. Click the row's actions button (⋯) and choose **Cancel**.
   2. In **Cancel Job?**, optionally enter a **Cancellation Reason** (up to 200 characters).
   3. Click **Cancel Job**. The toast "Job cancelled." appears and the job and its document become Cancelled.
