---
title: "Replace a model API key"
description: "Rename a saved model API key or replace the secret with a new key from the provider."
id: replace-api-key
sidebar_label: "Replace a model API key"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Replace a model API key

**Required permissions:** `model_registry.manage`

## Before you start

- **[Model API key rules](../../../reference/models/api-key-rules.md)**\
  A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

1. Open **Settings → Model API Keys** and find the key (**Search by API key name...**).
2. Open the row's menu (…) and choose **Edit**.
3. In **Edit AI Model API Key**, change the name or paste the new key into **Replace API Key (Optional)**. Leave it blank to keep the current key.
4. If you replaced the key, click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key updated successfully." appears.

Pipelines that use this key pick up the new value automatically.

## Used in these guides

- [Rotate a model API key](../replace-api-key.md) — Replace an expired or leaked AI provider key without changing your pipelines.
