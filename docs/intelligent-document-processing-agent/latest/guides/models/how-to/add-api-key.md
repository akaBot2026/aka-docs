---
title: "Add a model API key"
description: "Save an API key for an AI provider (Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter) so pipelines can use its models."
id: add-api-key
sidebar_label: "Add a model API key"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add a model API key

**Required permissions:** `model_registry.manage`

## Before you start

- **[Model API key rules](../../../reference/models/api-key-rules.md)**\
  A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

1. Open **Settings → Model API Keys** and click **Add API Key Model**.
2. In **Add AI Model API Key**, choose the provider in **Select AI Provider**.

   ![Add AI Model API Key dialog: (2) Select AI Provider, (3) API Key Name, (4) Test Connection button, (5) Save button](/static/img/scale-xtract/models/add-api-key-dialog.webp)

3. Enter an **API Key Name** (for example "Gemini Key Production") and paste the provider's **API Key**.
4. Click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key added successfully." appears and the key is listed with status Valid.
6. Select the key as **API Key (Credential)** when you create or edit a pipeline that uses this provider.

## Troubleshooting

- "API Key Is Invalid": check the key in the provider's console and paste it again.
- Name already exists: choose another name. See [Model API key rules](../../../reference/models/api-key-rules.md).

## Result

- [A valid model API key exists](../../../troubleshooting/models/api-key-valid.md) — Your organization has a saved API key for the AI provider you want to use, with status Valid.

## Used in these guides

- [Connect my AI provider account](../add-api-key.md) — Add an API key for Gemini, OpenAI, DeepSeek, Anthropic, FPT AI or OpenRouter so pipelines can use that provider's models.
- [Create a pipeline with the wizard](../../pipeline/how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
