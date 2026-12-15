---
title: "Delete a pipeline"
description: "Permanently delete a pipeline, all of its versions and its processing jobs."
id: delete
sidebar_label: "Delete a pipeline"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a pipeline

**Required permissions:** `pipeline.manage`

## Steps

1. Export the pipeline and any confirmed results you need to keep.
2. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Delete Pipeline**.
3. Read the warning and verify that this is the pipeline you want to remove. Deleting it cannot be undone.

   ![Delete Pipeline dialog with the title naming the pipeline highlighted (3) and Delete Pipeline highlighted (4)](/static/img/scale-xtract/pipeline/delete-dialog.webp)

4. Click **Delete Pipeline** to confirm. Related jobs, documents, and stored files are cleaned up asynchronously.

## Used in these guides

- [Delete a pipeline](../delete.md) — Permanently remove a pipeline with all its versions and jobs.
