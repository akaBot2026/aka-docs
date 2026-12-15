---
title: "Delete a pipeline through the API"
description: "Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline."
id: delete-via-api
sidebar_label: "Delete a pipeline through the API"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a pipeline through the API

**Required permissions:** `pipeline.manage`

## Before you start

- **[API key rules](../../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

1. Verify the target pipeline UUID and export any configuration or confirmed results you need to keep. Deletion cannot be undone.
2. Send `DELETE /core/api/v1/jobs/pipelines/{pipelineId}` to the Intelligent Document Processing Agent API host with the `x-api-key` header and no request body. The key must cover this pipeline and its creator must have `pipeline.manage`.
3. Check for HTTP 204. The pipeline and its versions are deleted; its jobs, documents, and stored files are cleaned up asynchronously.

## Troubleshooting

- HTTP 401 or 403: check the key status, creator permissions, and pipeline scope. HTTP 404: check that the pipeline UUID exists in this workspace.

## Prerequisites to check

- [An active API key exists](../../../troubleshooting/api/key-active.md) — You have an API key with status Active whose full value is stored in the calling system.

## Features used

- [Public REST API](../../api/features/public-api.md) — Lets external systems upload documents, start extraction jobs, read results, manage pipelines and read quota with an API key.

## Used in these guides

- [Delete a pipeline](../delete.md) — Permanently remove a pipeline with all its versions and jobs.
