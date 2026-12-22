---
title: "Retry a job"
description: "Failed and timed-out jobs can be retried from the Jobs list."
id: retry
sidebar_label: "Retry a job"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Retry a job

Failed and timed-out jobs can be retried from the Jobs list.

**When to use:**

- A job failed or timed out and the cause is fixed

## Before you start

- **[When a job can be retried or cancelled](./overview.md#job-action-rules)** — Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.
- **[Extraction quota](../quota/check-usage.md#extraction-quota)** — Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.
- **[Find a job and its status](./track.md)** — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

## Steps

1. Check the **Error Message** first and fix the cause if it is on your side (for example quota or the model API key).
2. Click the row's actions button (⋯) and choose **Retry**.  ![Jobs table with the Actions menu of a Failed job open and Retry highlighted above Delete](/static/img/scale-xtract/jobs/retry-menu.webp)
3. The toast "Job queued for retry." appears and the status changes to Processing.

## Troubleshooting

- Retry is missing: the job is not Failed or Timed Out. See [When a job can be retried or cancelled](./overview.md#job-action-rules).
- "Could not retry the Job.": you may lack the jobs.retry permission.

## Related

- [Upload a document for extraction](../documents/extract.md) — Upload a file to a published pipeline in the web app to start an extraction job.
