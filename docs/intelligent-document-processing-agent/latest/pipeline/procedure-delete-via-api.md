---
title: "Delete a pipeline through the API"
description: "Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline."
sidebar_position: 203
---

:::note Required permissions

`pipeline.manage`

:::

## Before You Start

- [An active API key exists](../api/state-key-active.md)

## Steps

1. Verify the target pipeline UUID and export any configuration or confirmed results you need to keep. Deletion cannot be undone.
2. Send `DELETE /core/api/v1/jobs/pipelines/{pipelineId}` to the Intelligent Document Processing Agent API host with the `x-api-key` header and no request body. The key must cover this pipeline and its creator must have `pipeline.manage`.
3. Check for HTTP 204. The pipeline and its versions are deleted; its jobs, documents, and stored files are cleaned up asynchronously.

## Failure handling

- HTTP 401 or 403: check the key status, creator permissions, and pipeline scope. HTTP 404: check that the pipeline UUID exists in this workspace.

## Related

**Uses**

- [Public REST API](../api/capability-public-api.md)

**Rules**

- [API key rules](../api/constraint-key-rules.md)
