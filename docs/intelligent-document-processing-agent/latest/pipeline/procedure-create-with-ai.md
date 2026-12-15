---
title: "Generate a pipeline from sample documents"
description: "Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish."
sidebar_position: 202
---

:::note Required permissions

`pipeline.manage`, `pipeline.publish`

:::

## Before You Start

- [A valid model API key exists](../models/state-api-key-valid.md) (optional)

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

## Failure handling

- "The configuration could not be generated.": try again with clearer or fewer sample documents, or use [Create a pipeline with the wizard](./procedure-create-manual.md).
- "Choose nonempty PDF, PNG, JPG or XML files with a combined size below 25 MB.": replace the samples.

## Related

**Uses**

- [AI pipeline generation](./capability-ai-generation.md)

**Rules**

- [Pipeline validation rules](./constraint-publish-validation.md)
- [Data retention policy](./constraint-retention.md)

**Result**

- [Pipeline has a published version](./state-published.md)
