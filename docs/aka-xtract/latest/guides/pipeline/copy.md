---
title: "Copy, import and export"
description: "Clone copies the latest published version within your organization. Export and import move the configuration as a JSON file, for example between environments. Neither copies correction memory."
id: copy
sidebar_label: "Copy, import and export"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Copy, import and export

Clone copies the latest published version within your organization. Export and import move the configuration as a JSON file, for example between environments. Neither copies correction memory.

**When to use:**

- User wants a new pipeline based on an existing one
- User wants to move a pipeline from staging to production

**On this page:**

- [Clone a pipeline](#clone-a-pipeline)
- [Import a pipeline](#import-a-pipeline)
- [Export a pipeline](#export-a-pipeline)

## Clone a pipeline

**Required permissions:** `pipeline.manage`

### Before you start

- **[Pipeline has a published version](./create.md#result)** — The pipeline has at least one published version, so documents can be uploaded to it.

### Steps

1. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Clone Pipeline**.  ![Published pipeline page with the More Pipeline Actions menu open and Clone Pipeline highlighted (1)](/static/img/scale-xtract/pipeline/clone-menu.webp)
2. Edit the name and description for the new pipeline.  ![Clone Pipeline dialog with Pipeline Name and Pipeline Description highlighted (2) and Clone Pipeline highlighted (3)](/static/img/scale-xtract/pipeline/clone-dialog.webp)
3. Click **Clone Pipeline**. The toast "Cloned the latest published Pipeline Version as Draft v1." appears.
4. Review the new draft and publish it with [Create, edit and publish a new version](./update.md).

Correction memory entries are not copied.

## Import a pipeline

### Before you start

- **[Export a pipeline version to JSON](#export-a-pipeline)** — Download a saved pipeline version as a JSON file that can be imported elsewhere.

### Steps

1. Open **Settings → Pipelines** and click **Import Pipeline...**.
2. Under **Pipeline JSON File**, choose the exported file (up to 5 MB).  ![Import Pipeline dialog: (2) Pipeline JSON File upload area, (3) New Pipeline Name (Optional), (4) Import Pipeline button](/static/img/scale-xtract/pipeline/import-dialog.webp)
3. Optionally enter a **New Pipeline Name (Optional)**. Leave it empty to use the name in the file.
4. Click **Import Pipeline**. The toast "Pipeline imported as Draft v1." appears.
5. Check the model and credential references, then publish the draft.

### Troubleshooting

- "Choose a valid Pipeline JSON export with formatVersion 1.": use a file exported from Intelligent Document Processing Agent.
- "Pipeline JSON files must not exceed 5 MB.": the file is too large.

## Export a pipeline

**Required permissions:** `pipeline.view`

### Steps

1. Open the pipeline and select the version to export.
2. Save any draft changes first. Export is disabled while there are unsaved changes.
3. Click **Export vN**. The browser downloads the JSON file.  ![Published pipeline page with the Export v1 button highlighted (3) next to the version selector](/static/img/scale-xtract/pipeline/export-button.webp)
