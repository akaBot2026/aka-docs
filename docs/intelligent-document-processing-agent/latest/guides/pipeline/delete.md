---
title: "Delete a pipeline"
description: "Permanently remove a pipeline with all its versions and jobs."
id: delete
sidebar_label: "Delete a pipeline"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a pipeline

**When to use:**

- User no longer needs a pipeline

Deleting a pipeline cannot be undone. Its versions are deleted and related processing jobs, documents, and stored files are cleaned up asynchronously.

## Ways to do this

- [Delete a pipeline](how-to/delete.md) — Permanently delete a pipeline, all of its versions and its processing jobs.
- [Delete a pipeline through the API](how-to/delete-via-api.md) — Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline.

## Before you start

- **[API key rules](../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

### [Delete a pipeline](how-to/delete.md)

[Delete a pipeline](how-to/delete.md)

1. Export the pipeline and any confirmed results you need to keep.
2. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Delete Pipeline**.
3. Read the warning and verify that this is the pipeline you want to remove. Deleting it cannot be undone.

   ![Delete Pipeline dialog with the title naming the pipeline highlighted (3) and Delete Pipeline highlighted (4)](/static/img/scale-xtract/pipeline/delete-dialog.webp)

4. Click **Delete Pipeline** to confirm. Related jobs, documents, and stored files are cleaned up asynchronously.

### [Delete a pipeline through the API](how-to/delete-via-api.md)

1. Check that [An active API key exists](../../troubleshooting/api/key-active.md).
   Open Integration → API Keys and check that the key's Status is Active (not Deactive, Expired or Revoked), its Scope includes the pipeline, and you still have the full key value saved.
   If this requirement is not met: follow [Create an API key](../api/how-to/create-key.md).
2. [Delete a pipeline through the API](how-to/delete-via-api.md)
   1. Verify the target pipeline UUID and export any configuration or confirmed results you need to keep. Deletion cannot be undone.
   2. Send `DELETE /core/api/v1/jobs/pipelines/{pipelineId}` to the Intelligent Document Processing Agent API host with the `x-api-key` header and no request body. The key must cover this pipeline and its creator must have `pipeline.manage`.
   3. Check for HTTP 204. The pipeline and its versions are deleted; its jobs, documents, and stored files are cleaned up asynchronously.

## Troubleshooting

### [Delete a pipeline through the API](how-to/delete-via-api.md)

- HTTP 401 or 403: check the key status, creator permissions, and pipeline scope. HTTP 404: check that the pipeline UUID exists in this workspace.
