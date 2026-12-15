---
title: "Replace a model API key"
description: "Rename a saved model API key or replace the secret with a new key from the provider."
sidebar_position: 203
---

:::note Required permissions

`model_registry.manage`

:::

## Steps

1. Open **Settings → Model API Keys** and find the key (**Search by API key name...**).
2. Open the row's menu (…) and choose **Edit**.
3. In **Edit AI Model API Key**, change the name or paste the new key into **Replace API Key (Optional)**. Leave it blank to keep the current key.
4. If you replaced the key, click **Test Connection** and wait for "API Key Is Valid".
5. Save. The toast "AI Model API Key updated successfully." appears.

Pipelines that use this key pick up the new value automatically.

## Related

**Rules**

- [Model API key rules](./constraint-api-key-rules.md)
