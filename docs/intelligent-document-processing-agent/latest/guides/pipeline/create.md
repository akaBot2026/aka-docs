---
title: "Create a document-extraction pipeline"
description: "Set up a pipeline that classifies documents and extracts the fields you need, then publish it so documents can be processed."
id: create
sidebar_label: "Create a document-extraction pipeline"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create a document-extraction pipeline

**When to use:**

- User wants to start extracting data from a new kind of document
- User has no pipeline yet and needs one before uploading documents
- User wants the AI to propose a pipeline configuration from sample files

A pipeline defines how Intelligent Document Processing Agent classifies a document and which fields it extracts. Create it with AI from sample documents, or configure every stage yourself, then publish it.

## Ways to do this

- [Generate a pipeline from sample documents](how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
- [Create a pipeline with the wizard](how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.

## Used in these guides

- [Intelligent Document Processing Agent](../../overview.md) — AI document extraction: build pipelines that classify documents and extract structured data, review results, and deliver them to your systems by API or webhook.

## Before you start

- **[Pipeline validation rules](../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.

## Steps

### [Generate a pipeline from sample documents](how-to/create-with-ai.md)

1. Check that [A valid model API key exists](../../troubleshooting/models/api-key-valid.md) (optional).
   Open Settings → Model API Keys and check that a key for the provider is listed with status Valid.
   If this requirement is not met: follow [Add a model API key](../models/how-to/add-api-key.md).
2. [Generate a pipeline from sample documents](how-to/create-with-ai.md)
   1. Open **Settings → Pipelines**, click **Create Pipeline**, then choose **Generate with AI**.
   2. Enter the **Pipeline Name** and optionally a **Pipeline Description (Optional)** and tags.
   3. Choose the **AI Model** (and its **API Key (Credential)** for a custom provider).
   4. Set the auto-approve, signature and learning options as needed.
   5. Under **Sample Documents**, click **Click to Upload Sample Documents...** and choose one or more representative files.

      ![Create Pipeline with AI form: (5) Sample Documents upload area, (6) Generate button](/static/img/scale-xtract/pipeline/auto-form.webp)

   6. Click **Generate** and wait ("Generating... This can take a few minutes.").
   7. On **Review Generated Configuration**, check and edit the generated prompts and JSON Schemas.
   8. Click **Publish**. To keep editing in the wizard first, click **Create Draft** instead.

### [Create a pipeline with the wizard](how-to/create-manual.md)

1. Check that [A valid model API key exists](../../troubleshooting/models/api-key-valid.md) (optional).
   Open Settings → Model API Keys and check that a key for the provider is listed with status Valid.
   If this requirement is not met: follow [Add a model API key](../models/how-to/add-api-key.md).
2. [Create a pipeline with the wizard](how-to/create-manual.md)
   1. Open **Settings → Pipelines**, click **Create Pipeline**, then choose **Start from scratch**.

      ![Create Pipeline menu with Start from scratch highlighted above Generate with AI](/static/img/scale-xtract/pipeline/create-menu.webp)

   2. On **Pipeline Details**, enter the **Pipeline Name**, and optionally a **Pipeline Description (Optional)** and **Pipeline Tags (Optional)**.

      ![Pipeline Details step of the wizard: (2) Pipeline Name, (3) AI Model selector, (4) Continue button](/static/img/scale-xtract/pipeline/details-form.webp)

   3. Choose the **AI Model**. If the model belongs to a custom provider, also choose its **API Key (Credential)**. The built-in **Intelligent Document Processing Agent AI** model needs no API key.
   4. Click **Continue**. Data retention is not set here: every pipeline uses the company's retention from the plan.
   5. On **Classification**, leave **Classify pages by document type** on if you need multiple types, or turn it back on before adding a second type. Use **Add document type** to choose a built-in type or create a custom one. In auto-generated mode, fill in **How to recognise it** for each type. Set **One file can contain several documents** and **Pages that match no type** as needed, then click **Continue**.

      ![Classification with Invoice and Purchase Order types, highlighting Add document type, a recognition hint, classification, splitting, and unmatched-page controls](/static/img/scale-xtract/pipeline/classification.webp)

   6. On **Extraction Mappings**, open each document type. Set its **Extraction Prompt** and define at least one field under **Field Settings** or in **Extraction JSON Schema**. Optionally add **Post-Process JavaScript**.

      ![Invoice extraction mapping editor with Extraction Prompt, Extraction JSON Schema, and Field Settings highlighted](/static/img/scale-xtract/pipeline/extraction-mapping.webp)

   7. Turn **Extract Signatures and Stamps** and **Learn from Reviewed Corrections** on or off, then click **Continue**.
   8. On **Approval Rules**, decide whether to **Auto-Approve Results** and set the **Confidence Threshold**, then click **Continue**.
   9. On **Review**, check the configuration and click **Publish Version**. To finish later, click **Save Draft** instead and publish from the pipeline page.

## Notes

- **[Data retention policy](../../reference/pipeline/retention.md)**\
  Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.

## Troubleshooting

### [Generate a pipeline from sample documents](how-to/create-with-ai.md)

- "The configuration could not be generated.": try again with clearer or fewer sample documents, or use [Create a pipeline with the wizard](how-to/create-manual.md).
- "Choose nonempty PDF, PNG, JPG or XML files with a combined size below 25 MB.": replace the samples.

### [Create a pipeline with the wizard](how-to/create-manual.md)

- "Pipeline configuration is invalid." or a field error: see [Pipeline validation rules](../../reference/pipeline/publish-validation.md).
- No API key to choose for a custom provider: add one first with [Add a model API key](../models/how-to/add-api-key.md).
- Extract Signatures and Stamps uses extra quota: each page with a signature or stamp costs 1 additional unit.
