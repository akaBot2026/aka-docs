---
title: "Find a job and its status"
description: "Search the Jobs list by job ID or document name and filter by pipeline, version and status."
id: find-job
sidebar_label: "Find a job and its status"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Find a job and its status

**Required permissions:** `jobs.read`

## Steps

1. Open **Monitoring → Jobs**.
2. Type a job ID or document name in **Search by Job ID or Document name...**.

   ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
5. Click **Refresh** to update statuses.

Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.

## Used in these guides

- [Check the status of a job](../track.md) — Find an extraction job and see whether it is processing, waiting for review, completed or failed, and why.
- [Upload a document for extraction](../../documents/how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.
- [Cancel a running job](cancel.md) — Stop a job that is still uploading or processing.
- [Delete a job](delete.md) — Permanently delete a job together with its document and stored file from the Jobs list.
- [Retry a failed job](retry.md) — Run a Failed or Timed Out job again from the Jobs list.
