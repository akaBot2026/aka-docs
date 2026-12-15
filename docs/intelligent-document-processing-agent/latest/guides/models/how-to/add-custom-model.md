---
title: "Add a custom model"
description: "Add a model that a provider released after the built-in catalog so pipelines can use it right away."
id: add-custom-model
sidebar_label: "Add a custom model"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add a custom model

**Required permissions:** `model_registry.manage`

## Before you start

- **[Custom model rules](../../../reference/models/custom-model-rules.md)**\
  Custom model IDs must match the provider's ID, cannot duplicate a system model, and each organization can add up to 500.

## Steps

1. Open **Settings → AI Providers** and click the provider's card (use **Search providers...** if needed).

   ![AI Providers page with provider cards (Google Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter); the OpenAI card is highlighted](/static/img/scale-xtract/models/providers.webp)

2. Click **Add Custom Model...**.
3. Enter the **Model ID** exactly as the provider API expects it (for example "gpt-5.9-mini"), and optionally a **Display Name** and **Description**.

   ![Add Custom Model dialog: (3) Model ID with Display Name and Description below, (4) Add Model button](/static/img/scale-xtract/models/custom-model-dialog.webp)

4. Click **Add Model**. The toast "Custom Model added" appears and the model shows a "Custom" badge.
5. Select the model as **AI Model** in a pipeline. You need an API key for this provider.

To change it later, open the model's **Model Actions** (…) menu and choose **Edit**, **Disable**/**Enable** or **Delete**.

## Prerequisites to check

- [A valid model API key exists](../../../troubleshooting/models/api-key-valid.md) — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

## Used in these guides

- [Use a newly released AI model](../add-custom-model.md) — Add a provider's new model that is not yet in the catalog and use it in pipelines.
