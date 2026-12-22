---
title: "Delete a pipeline"
description: "Deleting a pipeline cannot be undone. Its versions are deleted and related processing jobs, documents, and stored files are cleaned up asynchronously."
id: delete
sidebar_label: "Delete a pipeline"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a pipeline

Deleting a pipeline cannot be undone. Its versions are deleted and related processing jobs, documents, and stored files are cleaned up asynchronously.

**When to use:**

- User no longer needs a pipeline

**On this page:**

- [Delete a pipeline in the app](#delete-a-pipeline-in-the-app)
- [Delete a pipeline through the API](#delete-a-pipeline-through-the-api)

## Delete a pipeline in the app

**Required permissions:** `pipeline.manage`

### Steps

1. Export the pipeline and any confirmed results you need to keep.
2. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Delete Pipeline**.
3. Read the warning and verify that this is the pipeline you want to remove. Deleting it cannot be undone.  ![Delete Pipeline dialog with the title naming the pipeline highlighted (3) and Delete Pipeline highlighted (4)](/static/img/scale-xtract/pipeline/delete-dialog.webp)
4. Click **Delete Pipeline** to confirm. Related jobs, documents, and stored files are cleaned up asynchronously.

## Delete a pipeline through the API

### Before you start

- **[API key rules](../api/overview.md#api-key-rules)** — API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.
- **[An active API key exists](../api/create-key.md#result)** — You have an API key with status Active whose full value is stored in the calling system.

### Steps

1. Verify the target pipeline UUID and export any configuration or confirmed results you need to keep. Deletion cannot be undone.
2. Send `DELETE /core/api/v1/jobs/pipelines/{pipelineId}` to the Intelligent Document Processing Agent API host with the `x-api-key` header and no request body. The key must cover this pipeline and its creator must have `pipeline.manage`.
3. Check for HTTP 204. The pipeline and its versions are deleted; its jobs, documents, and stored files are cleaned up asynchronously.

### Troubleshooting

- HTTP 401 or 403: check the key status, creator permissions, and pipeline scope. HTTP 404: check that the pipeline UUID exists in this workspace.

## Related

- [Public REST API](../api/integrate.md#public-rest-api) — Lets external systems upload documents, start extraction jobs, read results, manage pipelines and read quota with an API key.
