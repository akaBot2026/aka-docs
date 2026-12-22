---
title: "Add a custom model"
description: "Custom models let your organization use a provider's model as soon as it is released."
id: add-custom-model
sidebar_label: "Add a custom model"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add a custom model

Custom models let your organization use a provider's model as soon as it is released.

**When to use:**

- The model the user wants is missing from the AI Model list

## Before you start

- **[A valid model API key exists](./add-api-key.md#result)** — Your organization has a saved API key for the AI provider you want to use, with status Valid. (optional)

## Steps

1. Open **Settings → AI Providers** and click the provider's card (use **Search providers...** if needed).  ![AI Providers page with provider cards (Google Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter); the OpenAI card is highlighted](/static/img/scale-xtract/models/providers.webp)
2. Click **Add Custom Model...**.
3. Enter the **Model ID** exactly as the provider API expects it (for example "gpt-5.9-mini"), and optionally a **Display Name** and **Description**.  ![Add Custom Model dialog: (3) Model ID with Display Name and Description below, (4) Add Model button](/static/img/scale-xtract/models/custom-model-dialog.webp)
4. Click **Add Model**. The toast "Custom Model added" appears and the model shows a "Custom" badge.
5. Select the model as **AI Model** in a pipeline. You need an API key for this provider.

To change it later, open the model's **Model Actions** (…) menu and choose **Edit**, **Disable**/**Enable** or **Delete**.

## Custom model rules

- **Model ID** is required, at most 200 characters, and cannot contain "..", "\\", control characters or empty path segments. Enter it exactly as the provider API expects it.
- It cannot duplicate a model that is already in the system catalog, and it cannot be changed after creation (create a new one instead).
- Up to 500 custom models per organization.
- Custom models are visible only to your organization. System models (badge "System") cannot be edited or deleted.
- Deleting a custom model removes it from the model list. Pipelines that already use it keep their configuration.
