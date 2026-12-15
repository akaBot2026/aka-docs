---
title: "Import a pipeline from JSON"
description: "Create a new pipeline as Draft v1 from an exported pipeline JSON file."
sidebar_position: 206
---

:::note Required permissions

`pipeline.manage`

:::

## Before You Start

- [Export a pipeline version to JSON](./procedure-export.md)

## Steps

1. Open **Settings → Pipelines** and click **Import Pipeline...**.
2. Under **Pipeline JSON File**, choose the exported file (up to 5 MB).

   ![Import Pipeline dialog: (2) Pipeline JSON File upload area, (3) New Pipeline Name (Optional), (4) Import Pipeline button](/static/img/scale-xtract/pipeline/import-dialog.webp)

3. Optionally enter a **New Pipeline Name (Optional)**. Leave it empty to use the name in the file.
4. Click **Import Pipeline**. The toast "Pipeline imported as Draft v1." appears.
5. Check the model and credential references, then publish the draft.

## Failure handling

- "Choose a valid Pipeline JSON export with formatVersion 1.": use a file exported from Intelligent Document Processing Agent.
- "Pipeline JSON files must not exceed 5 MB.": the file is too large.
