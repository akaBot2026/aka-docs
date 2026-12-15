---
title: "Connect my AI provider account"
description: "Add an API key for Gemini, OpenAI, DeepSeek, Anthropic, FPT AI or OpenRouter so pipelines can use that provider's models."
id: add-api-key
sidebar_label: "Connect my AI provider account"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Connect my AI provider account

**When to use:**

- User wants pipelines to use their own AI provider account
- The pipeline wizard asks for an API Key (Credential)

Models from external providers need an API key saved under Model API Keys. The built-in Default Internal Model works without one.

## Ways to do this

- [Add a model API key](how-to/add-api-key.md) — Save an API key for an AI provider (Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter) so pipelines can use its models.

## Used in these guides

- [Intelligent Document Processing Agent](../../overview.md) — AI document extraction: build pipelines that classify documents and extract structured data, review results, and deliver them to your systems by API or webhook.

## Before you start

- **[Model API key rules](../../reference/models/api-key-rules.md)**\
  A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

[Add a model API key](how-to/add-api-key.md)

1. Open **Settings → Model API Keys** and click **Add API Key Model**.
2. In **Add AI Model API Key**, choose the provider in **Select AI Provider**.

   ![Add AI Model API Key dialog: (2) Select AI Provider, (3) API Key Name, (4) Test Connection button, (5) Save button](/static/img/scale-xtract/models/add-api-key-dialog.webp)

3. Enter an **API Key Name** (for example "Gemini Key Production") and paste the provider's **API Key**.
4. Click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key added successfully." appears and the key is listed with status Valid.
6. Select the key as **API Key (Credential)** when you create or edit a pipeline that uses this provider.

## Troubleshooting

### [Add a model API key](how-to/add-api-key.md)

- "API Key Is Invalid": check the key in the provider's console and paste it again.
- Name already exists: choose another name. See [Model API key rules](../../reference/models/api-key-rules.md).
