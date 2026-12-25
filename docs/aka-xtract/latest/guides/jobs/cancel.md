---
title: "Cancel a job"
description: "Cancelling stops processing and marks the job and document as Cancelled."
id: cancel
sidebar_label: "Cancel a job"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Cancel a job

Cancelling stops processing and marks the job and document as Cancelled.

**When to use:**

- User uploaded a document by mistake and it is still processing

## Before you start

- **[When a job can be retried or cancelled](./overview.md#job-action-rules)** — Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.
- **[Find a job and its status](./track.md)** — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

## Steps

1. Click the row's actions button (⋯) and choose **Cancel**.
2. In **Cancel Job?**, optionally enter a **Cancellation Reason** (up to 200 characters).
3. Click **Cancel Job**. The toast "Job cancelled." appears and the job and its document become Cancelled.
