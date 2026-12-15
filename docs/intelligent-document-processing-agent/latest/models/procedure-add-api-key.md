---
title: "Add a model API key"
description: "Save an API key for an AI provider (Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter) so pipelines can use its models."
sidebar_position: 200
---

:::note Required permissions

`model_registry.manage`

:::

## Steps

1. Open **Settings → Model API Keys** and click **Add API Key Model**.
2. In **Add AI Model API Key**, choose the provider in **Select AI Provider**.

   ![Add AI Model API Key dialog: (2) Select AI Provider, (3) API Key Name, (4) Test Connection button, (5) Save button](/static/img/scale-xtract/models/add-api-key-dialog.webp)

3. Enter an **API Key Name** (for example "Gemini Key Production") and paste the provider's **API Key**.
4. Click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key added successfully." appears and the key is listed with status Valid.
6. Select the key as **API Key (Credential)** when you create or edit a pipeline that uses this provider.

## Failure handling

- "API Key Is Invalid": check the key in the provider's console and paste it again.
- Name already exists: choose another name. See [Model API key rules](./constraint-api-key-rules.md).

## Related

**Rules**

- [Model API key rules](./constraint-api-key-rules.md)

**Result**

- [A valid model API key exists](./state-api-key-valid.md)
