---
title: "Create, edit and publish a new version"
description: "Create a draft from a published version, change its configuration, and publish it as a new version."
sidebar_position: 208
---

:::note Required permissions

`pipeline.manage`, `pipeline.publish`

:::

## Steps

1. Open **Settings → Pipelines** and click the pipeline.
2. On the **Pipeline Setting** tab, pick the version to start from in the version selector and click **Create Draft**. If a draft already exists, select it instead.

   ![Pipeline Setting tab of a published pipeline: version selector showing the Published version, with the Create Draft button highlighted](/static/img/scale-xtract/pipeline/create-draft.webp)

3. Change the settings you need. To change classification, edit the document types under **Classification** and check **Classify pages by document type**, **One file can contain several documents**, and **Pages that match no type**. Review or regenerate the prompt and schema if the classifier was edited by hand.
4. If you changed the document types, check each type's prompts and fields under **Extraction Mappings**.
5. Click **Save Draft**.
6. Optionally test the draft with [Test a draft pipeline](./procedure-test-draft.md).
7. Click **Publish Version**. The toast "Pipeline Version N published." confirms it.

## Failure handling

- "already has a draft version": open the existing draft. See [One draft per pipeline](./constraint-single-draft.md).
- Publishing fails with a validation error: see [Pipeline validation rules](./constraint-publish-validation.md).

## Related

**Rules**

- [One draft per pipeline](./constraint-single-draft.md)
- [Pipeline validation rules](./constraint-publish-validation.md)

**Result**

- [Pipeline has a published version](./state-published.md)
- [Learn from Reviewed Corrections is on](./state-memory-learning-enabled.md)
