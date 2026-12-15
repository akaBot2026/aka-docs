---
title: "Retry a failed job"
description: "Run a Failed or Timed Out job again from the Jobs list."
id: retry
sidebar_label: "Retry a failed job"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Retry a failed job

**Required permissions:** `jobs.retry`

## Before you start

- **[When a job can be retried or cancelled](../../../reference/jobs/action-rules.md)**\
  Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.
- **[Extraction quota](../../../reference/quota/extraction-quota.md)**\
  Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.

## Steps

1. Check the **Error Message** first and fix the cause if it is on your side (for example quota or the model API key).
2. Click the row's actions button (⋯) and choose **Retry**.

   ![Jobs table with the Actions menu of a Failed job open and Retry highlighted above Delete](/static/img/scale-xtract/jobs/retry-menu.webp)

3. The toast "Job queued for retry." appears and the status changes to Processing.

## Troubleshooting

- Retry is missing: the job is not Failed or Timed Out. See [When a job can be retried or cancelled](../../../reference/jobs/action-rules.md).
- "Could not retry the Job.": you may lack the jobs.retry permission.

## Prerequisites to check

- [Find a job and its status](find-job.md) — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

## Used in these guides

- [Retry a failed job](../retry.md) — Process a failed or timed-out document again without uploading it again.
- [Upload a document for extraction](../../documents/how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.
