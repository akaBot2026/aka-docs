---
title: "Import a pipeline from JSON"
description: "Create a new pipeline as Draft v1 from an exported pipeline JSON file."
id: import
sidebar_label: "Import a pipeline from JSON"
sidebar_position: 8
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Import a pipeline from JSON

**Required permissions:** `pipeline.manage`

## Steps

1. Open **Settings → Pipelines** and click **Import Pipeline...**.
2. Under **Pipeline JSON File**, choose the exported file (up to 5 MB).

   ![Import Pipeline dialog: (2) Pipeline JSON File upload area, (3) New Pipeline Name (Optional), (4) Import Pipeline button](/static/img/scale-xtract/pipeline/import-dialog.webp)

3. Optionally enter a **New Pipeline Name (Optional)**. Leave it empty to use the name in the file.
4. Click **Import Pipeline**. The toast "Pipeline imported as Draft v1." appears.
5. Check the model and credential references, then publish the draft.

## Troubleshooting

- "Choose a valid Pipeline JSON export with formatVersion 1.": use a file exported from Intelligent Document Processing Agent.
- "Pipeline JSON files must not exceed 5 MB.": the file is too large.

## Prerequisites to check

- [Export a pipeline version to JSON](export.md) — Download a saved pipeline version as a JSON file that can be imported elsewhere.

## Used in these guides

- [Copy a pipeline](../copy.md) — Duplicate a pipeline in the same organization, or move its configuration to another environment.
