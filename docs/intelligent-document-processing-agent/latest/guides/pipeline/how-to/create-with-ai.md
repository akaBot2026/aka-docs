---
title: "Generate a pipeline from sample documents"
description: "Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish."
id: create-with-ai
sidebar_label: "Generate a pipeline from sample documents"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Generate a pipeline from sample documents

**Required permissions:** `pipeline.manage`, `pipeline.publish`

## Before you start

- **[Pipeline validation rules](../../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.
- **[Data retention policy](../../../reference/pipeline/retention.md)**\
  Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.

## Steps

1. Open **Settings → Pipelines**, click **Create Pipeline**, then choose **Generate with AI**.
2. Enter the **Pipeline Name** and optionally a **Pipeline Description (Optional)** and tags.
3. Choose the **AI Model** (and its **API Key (Credential)** for a custom provider).
4. Set the auto-approve, signature and learning options as needed.
5. Under **Sample Documents**, click **Click to Upload Sample Documents...** and choose one or more representative files.

   ![Create Pipeline with AI form: (5) Sample Documents upload area, (6) Generate button](/static/img/scale-xtract/pipeline/auto-form.webp)

6. Click **Generate** and wait ("Generating... This can take a few minutes.").
7. On **Review Generated Configuration**, check and edit the generated prompts and JSON Schemas.
8. Click **Publish**. To keep editing in the wizard first, click **Create Draft** instead.

## Troubleshooting

- "The configuration could not be generated.": try again with clearer or fewer sample documents, or use [Create a pipeline with the wizard](create-manual.md).
- "Choose nonempty PDF, PNG, JPG or XML files with a combined size below 25 MB.": replace the samples.

## Prerequisites to check

- [A valid model API key exists](../../../troubleshooting/models/api-key-valid.md) — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

## Features used

- [AI pipeline generation](../features/ai-generation.md) — Drafts a pipeline's classification and extraction prompts and JSON Schemas from sample documents using the AI model you choose.

## Result

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.

## Used in these guides

- [Create a document-extraction pipeline](../create.md) — Set up a pipeline that classifies documents and extracts the fields you need, then publish it so documents can be processed.
