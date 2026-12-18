---
title: "Replace a model API key"
description: "Replacing the key in place keeps every pipeline that uses it working."
id: replace-api-key
sidebar_label: "Replace a model API key"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Replace a model API key

Replacing the key in place keeps every pipeline that uses it working.

**When to use:**

- The provider key was rotated, expired or leaked
- Jobs fail because the provider rejects the key

## Before you start

- **[Model API key rules](./overview.md#model-api-key-rules)** — A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

1. Open **Settings → Model API Keys** and find the key (**Search by API key name...**).
2. Open the row's menu (…) and choose **Edit**.
3. In **Edit AI Model API Key**, change the name or paste the new key into **Replace API Key (Optional)**. Leave it blank to keep the current key.
4. If you replaced the key, click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key updated successfully." appears.

Pipelines that use this key pick up the new value automatically.
