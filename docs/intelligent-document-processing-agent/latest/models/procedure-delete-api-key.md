---
title: "Delete a model API key"
description: "Delete a model API key that no pipeline uses any more."
sidebar_position: 202
---

:::note Required permissions

`model_registry.manage`

:::

## Steps

1. Open **Settings → Model API Keys** and check the **Pipelines** column for the key. If pipelines still use it, switch them to another key first with [Create, edit and publish a new version](../pipeline/procedure-update-version.md).
2. Open the row's menu (…) and choose **Delete**.
3. In **Delete AI Model API Key?**, click **Delete API Key**.

## Related

**Rules**

- [Model API key rules](./constraint-api-key-rules.md)
