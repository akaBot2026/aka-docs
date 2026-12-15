---
title: "Check the status of a job"
description: "Find an extraction job and see whether it is processing, waiting for review, completed or failed, and why."
id: track
sidebar_label: "Check the status of a job"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Check the status of a job

**When to use:**

- User uploaded a document and wants to know its progress
- A document shows Failed and the user wants the reason

Every uploaded document creates a job. The Jobs list shows its status, error message and retry count across all pipelines.

## Ways to do this

- [Find a job and its status](how-to/find-job.md) — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

## Steps

[Find a job and its status](how-to/find-job.md)

1. Open **Monitoring → Jobs**.
2. Type a job ID or document name in **Search by Job ID or Document name...**.

   ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
5. Click **Refresh** to update statuses.

Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.
