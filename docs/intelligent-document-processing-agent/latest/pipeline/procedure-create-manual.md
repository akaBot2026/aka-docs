---
title: "Create a pipeline with the wizard"
description: "Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it."
sidebar_position: 201
---

:::note Required permissions

`pipeline.manage`, `pipeline.publish`

:::

## Before You Start

- [A valid model API key exists](../models/state-api-key-valid.md) (optional)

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

## Failure handling

- "Pipeline configuration is invalid." or a field error: see [Pipeline validation rules](./constraint-publish-validation.md).
- No API key to choose for a custom provider: add one first with [Add a model API key](../models/procedure-add-api-key.md).
- Extract Signatures and Stamps uses extra quota: each page with a signature or stamp costs 1 additional unit.

## Related

**Rules**

- [Pipeline validation rules](./constraint-publish-validation.md)
- [Data retention policy](./constraint-retention.md)

**Result**

- [Pipeline has a published version](./state-published.md)
