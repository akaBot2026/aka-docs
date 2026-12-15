---
title: "When a job can be retried or cancelled"
description: "Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled."
id: action-rules
sidebar_label: "When a job can be retried or cancelled"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# When a job can be retried or cancelled

**Requirement level:** Required

- **Retry** is available only for jobs with status Failed or Timed Out. Retrying sets the job back to Processing and increases its Retries count. Other statuses are rejected (HTTP 409).
- **Cancel** is available only for Uploading, Processing, Running or Waiting for External Service. Waiting for Review, Failed, Timed Out and Upload Failed jobs cannot be cancelled. Cancelling a Completed job has no effect.
- Cancelled and Upload Failed are final: such jobs cannot continue. Upload the document again instead.
- The Cancellation Reason can be up to 200 characters in the app.

## Used in these guides

- [Cancel a running job](../../guides/jobs/how-to/cancel.md) — Stop a job that is still uploading or processing.
- [Retry a failed job](../../guides/jobs/how-to/retry.md) — Run a Failed or Timed Out job again from the Jobs list.
