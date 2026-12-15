---
title: "Cancel a running job"
description: "Stop a job that is still uploading or processing."
id: cancel
sidebar_label: "Cancel a running job"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Cancel a running job

**Required permissions:** `jobs.cancel`

## Before you start

- **[When a job can be retried or cancelled](../../../reference/jobs/action-rules.md)**\
  Only Failed or Timed Out jobs can be retried, and only Uploading, Processing, Running or Waiting for External Service jobs can be cancelled.

## Steps

1. Click the row's actions button (⋯) and choose **Cancel**.
2. In **Cancel Job?**, optionally enter a **Cancellation Reason** (up to 200 characters).
3. Click **Cancel Job**. The toast "Job cancelled." appears and the job and its document become Cancelled.

## Prerequisites to check

- [Find a job and its status](find-job.md) — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

## Used in these guides

- [Stop a job that is processing](../cancel.md) — Cancel an extraction job that is still uploading or processing.
