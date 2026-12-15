---
title: "When a job can be retried or cancelled"
description: "Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled."
sidebar_position: 400
---

- **Retry** is available only for jobs with status Failed or Timed Out. Retrying sets the job back to Processing and increases its Retries count. Other statuses are rejected (HTTP 409).
- **Cancel** is available only for Uploading, Processing, Running or Waiting for External Service. Waiting for Review, Failed, Timed Out and Upload Failed jobs cannot be cancelled. Cancelling a Completed job has no effect.
- Cancelled and Upload Failed are final: such jobs cannot continue. Upload the document again instead.
- The Cancellation Reason can be up to 200 characters in the app.
