---
title: "Retry a failed job"
description: "Run a Failed or Timed Out job again from the Jobs list."
sidebar_position: 203
---

:::note Required permissions

`jobs.retry`

:::

## Before You Start

- [Find a job and its status](./procedure-find-job.md)

## Steps

1. Check the **Error Message** first and fix the cause if it is on your side (for example quota or the model API key).
2. Click the row's actions button (⋯) and choose **Retry**.

   ![Jobs table with the Actions menu of a Failed job open and Retry highlighted above Delete](/static/img/scale-xtract/jobs/retry-menu.webp)

3. The toast "Job queued for retry." appears and the status changes to Processing.

## Failure handling

- Retry is missing: the job is not Failed or Timed Out. See [When a job can be retried or cancelled](./constraint-action-rules.md).
- "Could not retry the Job.": you may lack the jobs.retry permission.

## Related

**Rules**

- [When a job can be retried or cancelled](./constraint-action-rules.md)
- [Extraction quota](../quota/constraint-extraction-quota.md)
