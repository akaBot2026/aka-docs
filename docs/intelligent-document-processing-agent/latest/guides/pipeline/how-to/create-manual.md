---
title: "Create a pipeline with the wizard"
description: "Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it."
id: create-manual
sidebar_label: "Create a pipeline with the wizard"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create a pipeline with the wizard

**Required permissions:** `pipeline.manage`, `pipeline.publish`

## Before you start

- **[Pipeline validation rules](../../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.
- **[Data retention policy](../../../reference/pipeline/retention.md)**\
  Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.

## Steps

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

## Troubleshooting

- "Pipeline configuration is invalid." or a field error: see [Pipeline validation rules](../../../reference/pipeline/publish-validation.md).
- No API key to choose for a custom provider: add one first with [Add a model API key](../../models/how-to/add-api-key.md).
- Extract Signatures and Stamps uses extra quota: each page with a signature or stamp costs 1 additional unit.

## Prerequisites to check

- [A valid model API key exists](../../../troubleshooting/models/api-key-valid.md) — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

## Result

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.

## Used in these guides

- [Classify documents by type](../classify.md) — Define document types in a pipeline, choose whether to split a file into several documents, and configure extraction for each type.
- [Create a document-extraction pipeline](../create.md) — Set up a pipeline that classifies documents and extracts the fields you need, then publish it so documents can be processed.
- [Generate a pipeline from sample documents](create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
