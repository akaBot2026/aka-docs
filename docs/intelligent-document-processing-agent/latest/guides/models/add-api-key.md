---
title: "Add a model API key"
description: "Models from external providers need an API key saved under Model API Keys. The built-in Default Internal Model works without one."
id: add-api-key
sidebar_label: "Add a model API key"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Add a model API key

Models from external providers need an API key saved under Model API Keys. The built-in Default Internal Model works without one.

**When to use:**

- User wants pipelines to use their own AI provider account
- The pipeline wizard asks for an API Key (Credential)

## Before you start

- **[Model API key rules](./overview.md#model-api-key-rules)** — A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

1. Open **Settings → Model API Keys** and click **Add API Key Model**.
2. In **Add AI Model API Key**, choose the provider in **Select AI Provider**.  ![Add AI Model API Key dialog: (2) Select AI Provider, (3) API Key Name, (4) Test Connection button, (5) Save button](/static/img/scale-xtract/models/add-api-key-dialog.webp)
3. Enter an **API Key Name** (for example "Gemini Key Production") and paste the provider's **API Key**.
4. Click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key added successfully." appears and the key is listed with status Valid.
6. Select the key as **API Key (Credential)** when you create or edit a pipeline that uses this provider.

## Result

**A valid model API key exists** — **Check:** Open Settings → Model API Keys and check that a key for the provider is listed with status Valid.

Needed only for models from a custom provider. The built-in Default Internal Model needs no API key.

## Troubleshooting

- "API Key Is Invalid": check the key in the provider's console and paste it again.
- Name already exists: choose another name. See [Model API key rules](./overview.md#model-api-key-rules).

## Related

- [Create a pipeline with the wizard](../pipeline/create.md#create-a-pipeline-with-the-wizard) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
