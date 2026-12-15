---
title: "Create, edit and publish a new version"
description: "Create a draft from a published version, change its configuration, and publish it as a new version."
id: update-version
sidebar_label: "Create, edit and publish a new version"
sidebar_position: 10
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create, edit and publish a new version

**Required permissions:** `pipeline.manage`, `pipeline.publish`

## Before you start

- **[One draft per pipeline](../../../reference/pipeline/single-draft.md)**\
  Published versions are read-only and a pipeline can have only one draft version at a time.
- **[Pipeline validation rules](../../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.

## Steps

1. Open **Settings → Pipelines** and click the pipeline.
2. On the **Pipeline Setting** tab, pick the version to start from in the version selector and click **Create Draft**. If a draft already exists, select it instead.

   ![Pipeline Setting tab of a published pipeline: version selector showing the Published version, with the Create Draft button highlighted](/static/img/scale-xtract/pipeline/create-draft.webp)

3. Change the settings you need. To change classification, edit the document types under **Classification** and check **Classify pages by document type**, **One file can contain several documents**, and **Pages that match no type**. Review or regenerate the prompt and schema if the classifier was edited by hand.
4. If you changed the document types, check each type's prompts and fields under **Extraction Mappings**.
5. Click **Save Draft**.
6. Optionally test the draft with [Test a draft pipeline](test-draft.md).
7. Click **Publish Version**. The toast "Pipeline Version N published." confirms it.

## Troubleshooting

- "already has a draft version": open the existing draft. See [One draft per pipeline](../../../reference/pipeline/single-draft.md).
- Publishing fails with a validation error: see [Pipeline validation rules](../../../reference/pipeline/publish-validation.md).

## Result

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.
- [Learn from Reviewed Corrections is on](../../../troubleshooting/pipeline/memory-learning-enabled.md) — The pipeline's published version has Learn from Reviewed Corrections turned on.

## Used in these guides

- [Classify documents by type](../classify.md) — Define document types in a pipeline, choose whether to split a file into several documents, and configure extraction for each type.
- [Change a published pipeline](../update.md) — Edit a pipeline's prompts, fields or rules by publishing a new version.
- [Delete a model API key](../../models/how-to/delete-api-key.md) — Delete a model API key that no pipeline uses any more.
- [Clone a pipeline](clone.md) — Create a new pipeline whose Draft v1 copies the latest published version of an existing pipeline.
