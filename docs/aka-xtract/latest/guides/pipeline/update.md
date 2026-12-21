---
title: "Publish a new version"
description: "Published versions never change. To change a pipeline, create a draft, edit it, and publish it as a new version."
id: update
sidebar_label: "Publish a new version"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Publish a new version

Published versions never change. To change a pipeline, create a draft, edit it, and publish it as a new version.

**When to use:**

- User wants to add or change extracted fields
- User sees that a published pipeline is read-only
- User wants to change the AI model or approval rules

## Before you start

- **[Pipeline validation rules](./overview.md#pipeline-validation-rules)** — A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.

## Steps

1. Open **Settings → Pipelines** and click the pipeline.
2. On the **Pipeline Setting** tab, pick the version to start from in the version selector and click **Create Draft**. If a draft already exists, select it instead.  ![Pipeline Setting tab of a published pipeline: version selector showing the Published version, with the Create Draft button highlighted](/static/img/scale-xtract/pipeline/create-draft.webp)
3. Change the settings you need. To change classification, edit the document types under **Classification** and check **Classify pages by document type**, **One file can contain several documents**, and **Pages that match no type**. Review or regenerate the prompt and schema if the classifier was edited by hand.
4. If you changed the document types, check each type's prompts and fields under **Extraction Mappings**.
5. Click **Save Draft**.
6. Optionally test the draft with [Test a draft pipeline](./test.md).
7. Click **Publish Version**. The toast "Pipeline Version N published." confirms it.

## Result

- [Pipeline has a published version](./create.md#result) — The pipeline has at least one published version, so documents can be uploaded to it.

- [Learn from Reviewed Corrections is on](../memory/teach-ai.md#check-learn-from-reviewed-corrections-is-on) — The pipeline's published version has Learn from Reviewed Corrections turned on.

## Troubleshooting

- "already has a draft version": open the existing draft. See [One draft per pipeline](#one-draft-per-pipeline).
- Publishing fails with a validation error: see [Pipeline validation rules](./overview.md#pipeline-validation-rules).

## One draft per pipeline

- A published version cannot be edited: "This published version is read-only. Create a Draft to make changes."
- Only one draft can exist per pipeline. Creating a second draft is rejected because the pipeline "already has a draft version". Open the existing draft instead, or publish it first.
- Publishing a draft turns it into a new version that cannot be changed.

## Related

- [Delete a model API key](../models/delete-api-key.md) — Delete a model API key that no pipeline uses any more.
- [Clone a pipeline](./copy.md#clone-a-pipeline) — Create a new pipeline whose Draft v1 copies the latest published version of an existing pipeline.
