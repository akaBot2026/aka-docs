---
title: "Find a job and its status"
description: "Search the Jobs list by job ID or document name and filter by pipeline, version and status."
sidebar_position: 202
---

:::note Required permissions

`jobs.read`

:::

## Steps

1. Open **Monitoring → Jobs**.
2. Type a job ID or document name in **Search by Job ID or Document name...**.

   ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
5. Click **Refresh** to update statuses.

Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.
