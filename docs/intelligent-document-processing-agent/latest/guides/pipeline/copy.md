---
title: "Copy a pipeline"
description: "Duplicate a pipeline in the same organization, or move its configuration to another environment."
id: copy
sidebar_label: "Copy a pipeline"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Copy a pipeline

**When to use:**

- User wants a new pipeline based on an existing one
- User wants to move a pipeline from staging to production

Clone copies the latest published version within your organization. Export and import move the configuration as a JSON file, for example between environments. Neither copies correction memory.

## Ways to do this

- [Clone a pipeline](how-to/clone.md) — Create a new pipeline whose Draft v1 copies the latest published version of an existing pipeline.
- [Import a pipeline from JSON](how-to/import.md) — Create a new pipeline as Draft v1 from an exported pipeline JSON file.

## Steps

### [Clone a pipeline](how-to/clone.md)

1. Check that [Pipeline has a published version](../../troubleshooting/pipeline/published.md).
   Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.
   If this requirement is not met: follow [Generate a pipeline from sample documents](how-to/create-with-ai.md) or [Create a pipeline with the wizard](how-to/create-manual.md) or [Create, edit and publish a new version](how-to/update-version.md).
2. [Clone a pipeline](how-to/clone.md)
   1. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Clone Pipeline**.

      ![Published pipeline page with the More Pipeline Actions menu open and Clone Pipeline highlighted (1)](/static/img/scale-xtract/pipeline/clone-menu.webp)

   2. Edit the name and description for the new pipeline.

      ![Clone Pipeline dialog with Pipeline Name and Pipeline Description highlighted (2) and Clone Pipeline highlighted (3)](/static/img/scale-xtract/pipeline/clone-dialog.webp)

   3. Click **Clone Pipeline**. The toast "Cloned the latest published Pipeline Version as Draft v1." appears.
   4. Review the new draft and publish it with [Create, edit and publish a new version](how-to/update-version.md).

   Correction memory entries are not copied.

### [Import a pipeline from JSON](how-to/import.md)

1. [Export a pipeline version to JSON](how-to/export.md)
   1. Open the pipeline and select the version to export.
   2. Save any draft changes first. Export is disabled while there are unsaved changes.
   3. Click **Export vN**. The browser downloads the JSON file.

      ![Published pipeline page with the Export v1 button highlighted (3) next to the version selector](/static/img/scale-xtract/pipeline/export-button.webp)
2. [Import a pipeline from JSON](how-to/import.md)
   1. Open **Settings → Pipelines** and click **Import Pipeline...**.
   2. Under **Pipeline JSON File**, choose the exported file (up to 5 MB).

      ![Import Pipeline dialog: (2) Pipeline JSON File upload area, (3) New Pipeline Name (Optional), (4) Import Pipeline button](/static/img/scale-xtract/pipeline/import-dialog.webp)

   3. Optionally enter a **New Pipeline Name (Optional)**. Leave it empty to use the name in the file.
   4. Click **Import Pipeline**. The toast "Pipeline imported as Draft v1." appears.
   5. Check the model and credential references, then publish the draft.

## Troubleshooting

### [Import a pipeline from JSON](how-to/import.md)

- "Choose a valid Pipeline JSON export with formatVersion 1.": use a file exported from Intelligent Document Processing Agent.
- "Pipeline JSON files must not exceed 5 MB.": the file is too large.
