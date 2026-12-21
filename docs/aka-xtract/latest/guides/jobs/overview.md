---
title: "Jobs"
description: "Follow extraction jobs, retry the ones that failed, or stop one that is still running."
id: overview
sidebar_label: "Jobs"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Jobs

Follow extraction jobs, retry the ones that failed, or stop one that is still running.

## Pages in this section

- [Track a job](./track.md) — Every uploaded document creates a job. The Jobs list shows its status, error message and retry count across all pipelines.
- [Retry a job](./retry.md) — Failed and timed-out jobs can be retried from the Jobs list.
- [Cancel a job](./cancel.md) — Cancelling stops processing and marks the job and document as Cancelled.

## Job action rules

- **Retry** is available only for jobs with status Failed or Timed Out. Retrying sets the job back to Processing and increases its Retries count. Other statuses are rejected (HTTP 409).
- **Cancel** is available only for Uploading, Processing, Running or Waiting for External Service. Waiting for Review, Failed, Timed Out and Upload Failed jobs cannot be cancelled. Cancelling a Completed job has no effect.
- Cancelled and Upload Failed are final: such jobs cannot continue. Upload the document again instead.
- The Cancellation Reason can be up to 200 characters in the app.
