---
title: "Classify documents by type"
description: "Define document types in a pipeline, choose whether to split a file into several documents, and configure extraction for each type."
id: classify
sidebar_label: "Classify documents by type"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Classify documents by type

**When to use:**

- User wants one pipeline to recognise different types of documents and extract different fields for each type
- User wants to split a file into several documents or choose what to do with unrecognised pages

Under **Classification**, define the types the pipeline handles. With classification off, a single-type pipeline extracts the entire file as that type.

- Turn on **One file can contain several documents** to extract multiple recognised documents from one file. With it off, only the first matching document is extracted, including its pages.
- Under **Pages that match no type**, choose **Send to Human Review** or **Skip these pages**. Unrecognised pages are not extracted in either case.
- The wizard generates the classification prompt and schema from the document types. If you edit them under **Advanced settings: prompt & JSON schema**, later type changes do not update them. Use **Regenerate from document types** to resume automatic updates; this replaces your custom prompt and schema.

## Ways to do this

- [Create, edit and publish a new version](how-to/update-version.md) — Create a draft from a published version, change its configuration, and publish it as a new version.
- [Create a pipeline with the wizard](how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.

## Before you start

- **[One draft per pipeline](../../reference/pipeline/single-draft.md)**\
  Published versions are read-only and a pipeline can have only one draft version at a time.
- **[Pipeline validation rules](../../reference/pipeline/publish-validation.md)**\
  A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid.

## Steps

### [Create, edit and publish a new version](how-to/update-version.md)

[Create, edit and publish a new version](how-to/update-version.md)

1. Open **Settings → Pipelines** and click the pipeline.
2. On the **Pipeline Setting** tab, pick the version to start from in the version selector and click **Create Draft**. If a draft already exists, select it instead.

   ![Pipeline Setting tab of a published pipeline: version selector showing the Published version, with the Create Draft button highlighted](/static/img/scale-xtract/pipeline/create-draft.webp)

3. Change the settings you need. To change classification, edit the document types under **Classification** and check **Classify pages by document type**, **One file can contain several documents**, and **Pages that match no type**. Review or regenerate the prompt and schema if the classifier was edited by hand.
4. If you changed the document types, check each type's prompts and fields under **Extraction Mappings**.
5. Click **Save Draft**.
6. Optionally test the draft with [Test a draft pipeline](how-to/test-draft.md).
7. Click **Publish Version**. The toast "Pipeline Version N published." confirms it.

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

### [Create, edit and publish a new version](how-to/update-version.md)

- "already has a draft version": open the existing draft. See [One draft per pipeline](../../reference/pipeline/single-draft.md).
- Publishing fails with a validation error: see [Pipeline validation rules](../../reference/pipeline/publish-validation.md).

### [Create a pipeline with the wizard](how-to/create-manual.md)

- "Pipeline configuration is invalid." or a field error: see [Pipeline validation rules](../../reference/pipeline/publish-validation.md).
- No API key to choose for a custom provider: add one first with [Add a model API key](../models/how-to/add-api-key.md).
- Extract Signatures and Stamps uses extra quota: each page with a signature or stamp costs 1 additional unit.
