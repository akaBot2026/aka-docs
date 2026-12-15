---
title: "Change a published pipeline"
description: "Edit a pipeline's prompts, fields or rules by publishing a new version."
id: update
sidebar_label: "Change a published pipeline"
sidebar_position: 8
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change a published pipeline

**When to use:**

- User wants to add or change extracted fields
- User sees that a published pipeline is read-only
- User wants to change the AI model or approval rules

Published versions never change. To change a pipeline, create a draft, edit it, and publish it as a new version.

## Ways to do this

- [Create, edit and publish a new version](how-to/update-version.md) — Create a draft from a published version, change its configuration, and publish it as a new version.

## Before you start

- **[One draft per pipeline](../../reference/pipeline/single-draft.md)**\
  Published versions are read-only and a pipeline can have only one draft version at a time.
- **[Pipeline validation rules](../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.

## Steps

[Create, edit and publish a new version](how-to/update-version.md)

1. Open **Settings → Pipelines** and click the pipeline.
2. On the **Pipeline Setting** tab, pick the version to start from in the version selector and click **Create Draft**. If a draft already exists, select it instead.

   ![Pipeline Setting tab of a published pipeline: version selector showing the Published version, with the Create Draft button highlighted](/static/img/scale-xtract/pipeline/create-draft.webp)

3. Change the settings you need. To change classification, edit the document types under **Classification** and check **Classify pages by document type**, **One file can contain several documents**, and **Pages that match no type**. Review or regenerate the prompt and schema if the classifier was edited by hand.
4. If you changed the document types, check each type's prompts and fields under **Extraction Mappings**.
5. Click **Save Draft**.
6. Optionally test the draft with [Test a draft pipeline](how-to/test-draft.md).
7. Click **Publish Version**. The toast "Pipeline Version N published." confirms it.

## Troubleshooting

### [Create, edit and publish a new version](how-to/update-version.md)

- "already has a draft version": open the existing draft. See [One draft per pipeline](../../reference/pipeline/single-draft.md).
- Publishing fails with a validation error: see [Pipeline validation rules](../../reference/pipeline/publish-validation.md).
