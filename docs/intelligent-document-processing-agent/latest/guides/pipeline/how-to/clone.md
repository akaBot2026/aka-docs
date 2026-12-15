---
title: "Clone a pipeline"
description: "Create a new pipeline whose Draft v1 copies the latest published version of an existing pipeline."
id: clone
sidebar_label: "Clone a pipeline"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Clone a pipeline

**Required permissions:** `pipeline.manage`

## Steps

1. Open the pipeline, then open **More Pipeline Actions** (…) and choose **Clone Pipeline**.

   ![Published pipeline page with the More Pipeline Actions menu open and Clone Pipeline highlighted (1)](/static/img/scale-xtract/pipeline/clone-menu.webp)

2. Edit the name and description for the new pipeline.

   ![Clone Pipeline dialog with Pipeline Name and Pipeline Description highlighted (2) and Clone Pipeline highlighted (3)](/static/img/scale-xtract/pipeline/clone-dialog.webp)

3. Click **Clone Pipeline**. The toast "Cloned the latest published Pipeline Version as Draft v1." appears.
4. Review the new draft and publish it with [Create, edit and publish a new version](update-version.md).

Correction memory entries are not copied.

## Prerequisites to check

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.

## Used in these guides

- [Copy a pipeline](../copy.md) — Duplicate a pipeline in the same organization, or move its configuration to another environment.
