---
title: "Use a newly released AI model"
description: "Add a provider's new model that is not yet in the catalog and use it in pipelines."
id: add-custom-model
sidebar_label: "Use a newly released AI model"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Use a newly released AI model

**When to use:**

- The model the user wants is missing from the AI Model list

Custom models let your organization use a provider's model as soon as it is released.

## Ways to do this

- [Add a custom model](how-to/add-custom-model.md) — Add a model that a provider released after the built-in catalog so pipelines can use it right away.

## Before you start

- **[Custom model rules](../../reference/models/custom-model-rules.md)**\
  Custom model IDs must match the provider's ID, cannot duplicate a system model, and each organization can add up to 500.

## Steps

1. Check that [A valid model API key exists](../../troubleshooting/models/api-key-valid.md) (optional).
   Open Settings → Model API Keys and check that a key for the provider is listed with status Valid.
   If this requirement is not met: follow [Add a model API key](how-to/add-api-key.md).
2. [Add a custom model](how-to/add-custom-model.md)
   1. Open **Settings → AI Providers** and click the provider's card (use **Search providers...** if needed).

      ![AI Providers page with provider cards (Google Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter); the OpenAI card is highlighted](/static/img/scale-xtract/models/providers.webp)

   2. Click **Add Custom Model...**.
   3. Enter the **Model ID** exactly as the provider API expects it (for example "gpt-5.9-mini"), and optionally a **Display Name** and **Description**.

      ![Add Custom Model dialog: (3) Model ID with Display Name and Description below, (4) Add Model button](/static/img/scale-xtract/models/custom-model-dialog.webp)

   4. Click **Add Model**. The toast "Custom Model added" appears and the model shows a "Custom" badge.
   5. Select the model as **AI Model** in a pipeline. You need an API key for this provider.

   To change it later, open the model's **Model Actions** (…) menu and choose **Edit**, **Disable**/**Enable** or **Delete**.
