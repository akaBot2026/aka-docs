---
title: "Track a job"
description: "Every uploaded document creates a job. The Jobs list shows its status, error message and retry count across all pipelines."
id: track
sidebar_label: "Track a job"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Track a job

Every uploaded document creates a job. The Jobs list shows its status, error message and retry count across all pipelines.

**When to use:**

- User uploaded a document and wants to know its progress
- A document shows Failed and the user wants the reason

## Steps

1. Open **Monitoring → Jobs**.
2. Type a job ID or document name in **Search by Job ID or Document name...**.  ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)
3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
5. Click **Refresh** to update statuses.

Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.

## Related

- [Upload a document for extraction](../documents/extract.md) — Upload a file to a published pipeline in the web app to start an extraction job.
- [Cancel a running job](./cancel.md) — Stop a job that is still uploading or processing.
- [Delete a job](../documents/delete.md#delete-jobs) — Permanently delete a job together with its document and stored file from the Jobs list.
- [Retry a failed job](./retry.md) — Run a Failed or Timed Out job again from the Jobs list.
