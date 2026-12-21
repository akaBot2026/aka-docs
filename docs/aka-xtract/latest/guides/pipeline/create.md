---
title: "Create a pipeline"
description: "A pipeline defines how Intelligent Document Processing Agent classifies a document and which fields it extracts. Create it with AI from sample documents, or configure every stage yourself, then publish it."
id: create
sidebar_label: "Create a pipeline"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create a pipeline

A pipeline defines how Intelligent Document Processing Agent classifies a document and which fields it extracts. Create it with AI from sample documents, or configure every stage yourself, then publish it.

**When to use:**

- User wants to start extracting data from a new kind of document
- User has no pipeline yet and needs one before uploading documents
- User wants the AI to propose a pipeline configuration from sample files

**On this page:**

- [Generate a pipeline with AI](#generate-a-pipeline-with-ai)
- [Create a pipeline with the wizard](#create-a-pipeline-with-the-wizard)

## Generate a pipeline with AI

**Required permissions:** `pipeline.manage`, `pipeline.publish`

### Before you start

- **[Pipeline validation rules](./overview.md#pipeline-validation-rules)** — A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.
- **[Data retention policy](../quota/check-usage.md#data-retention-policy)** — Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.
- **[A valid model API key exists](../models/add-api-key.md#result)** — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

### Steps

1. Open **Settings → Pipelines**, click **Create Pipeline**, then choose **Generate with AI**.
2. Enter the **Pipeline Name** and optionally a **Pipeline Description (Optional)** and tags.
3. Choose the **AI Model** (and its **API Key (Credential)** for a custom provider).
4. Set the auto-approve, signature and learning options as needed.
5. Under **Sample Documents**, click **Click to Upload Sample Documents...** and choose one or more representative files.  ![Create Pipeline with AI form: (5) Sample Documents upload area, (6) Generate button](/static/img/scale-xtract/pipeline/auto-form.webp)
6. Click **Generate** and wait ("Generating... This can take a few minutes.").
7. On **Review Generated Configuration**, check and edit the generated prompts and JSON Schemas.
8. Click **Publish**. To keep editing in the wizard first, click **Create Draft** instead.

### Result

**Pipeline has a published version** — **Check:** Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.

Uploads to a pipeline without a published version are blocked: the Documents page shows "Publish this Pipeline before uploading Documents.", and the API rejects the job with HTTP 409.

### Troubleshooting

- "The configuration could not be generated.": try again with clearer or fewer sample documents, or use [Create a pipeline with the wizard](#create-a-pipeline-with-the-wizard).
- "Choose nonempty PDF, PNG, JPG or XML files with a combined size below 25 MB.": replace the samples.

## Create a pipeline with the wizard

### Before you start

- **[A valid model API key exists](../models/add-api-key.md#result)** — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

### Steps

1. Open **Settings → Pipelines**, click **Create Pipeline**, then choose **Start from scratch**.  ![Create Pipeline menu with Start from scratch highlighted above Generate with AI](/static/img/scale-xtract/pipeline/create-menu.webp)
2. On **Pipeline Details**, enter the **Pipeline Name**, and optionally a **Pipeline Description (Optional)** and **Pipeline Tags (Optional)**.  ![Pipeline Details step of the wizard: (2) Pipeline Name, (3) AI Model selector, (4) Continue button](/static/img/scale-xtract/pipeline/details-form.webp)
3. Choose the **AI Model**. If the model belongs to a custom provider, also choose its **API Key (Credential)**. The built-in **Intelligent Document Processing Agent AI** model needs no API key.
4. Click **Continue**. Data retention is not set here: every pipeline uses the company's retention from the plan.
5. On **Classification**, leave **Classify pages by document type** on if you need multiple types, or turn it back on before adding a second type. Use **Add document type** to choose a built-in type or create a custom one. In auto-generated mode, fill in **How to recognise it** for each type. Set **One file can contain several documents** and **Pages that match no type** as needed, then click **Continue**.  ![Classification with Invoice and Purchase Order types, highlighting Add document type, a recognition hint, classification, splitting, and unmatched-page controls](/static/img/scale-xtract/pipeline/classification.webp)
6. On **Extraction Mappings**, open each document type. Set its **Extraction Prompt** and define at least one field under **Field Settings** or in **Extraction JSON Schema**. Optionally add **Post-Process JavaScript**.  ![Invoice extraction mapping editor with Extraction Prompt, Extraction JSON Schema, and Field Settings highlighted](/static/img/scale-xtract/pipeline/extraction-mapping.webp)
7. Turn **Extract Signatures and Stamps** and **Learn from Reviewed Corrections** on or off, then click **Continue**.
8. On **Approval Rules**, decide whether to **Auto-Approve Results** and set the **Confidence Threshold**, then click **Continue**.
9. On **Review**, check the configuration and click **Publish Version**. To finish later, click **Save Draft** instead and publish from the pipeline page.

### Troubleshooting

- "Pipeline configuration is invalid." or a field error: see [Pipeline validation rules](./overview.md#pipeline-validation-rules).
- No API key to choose for a custom provider: add one first with [Add a model API key](../models/add-api-key.md).
- Extract Signatures and Stamps uses extra quota: each page with a signature or stamp costs 1 additional unit.

## Classification settings

Under **Classification**, define the types the pipeline handles. With classification off, a single-type pipeline extracts the entire file as that type.

- Turn on **One file can contain several documents** to extract multiple recognised documents from one file. With it off, only the first matching document is extracted, including its pages.
- Under **Pages that match no type**, choose **Send to Human Review** or **Skip these pages**. Unrecognised pages are not extracted in either case.
- The wizard generates the classification prompt and schema from the document types. If you edit them under **Advanced settings: prompt & JSON schema**, later type changes do not update them. Use **Regenerate from document types** to resume automatic updates; this replaces your custom prompt and schema.

## AI pipeline generation

Create Pipeline → Create Auto lets the AI model read sample documents and draft the Classification and Extraction Mapping prompts and JSON Schemas. You review and edit the result before saving it.

Limits:

- Sample Documents must be non-empty PDF, PNG, JPG or XML files with a combined size below 25 MB.
- The combined page count must not exceed the limit shown on the form ("Total page limit across all Sample Documents"). Each image or XML file counts as one page. The limit is configured per environment. PDF pages are counted before generation starts: "The Sample Documents have N pages in total, more than the limit of M. Remove a file or choose shorter ones."
- All samples are deleted from storage after generation, including failed generations.
- Generation can take a few minutes.
