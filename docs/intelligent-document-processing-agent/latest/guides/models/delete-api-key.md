---
title: "Delete a model API key"
description: "Keys still used by a pipeline must be replaced in those pipelines first."
id: delete-api-key
sidebar_label: "Delete a model API key"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a model API key

Keys still used by a pipeline must be replaced in those pipelines first.

**When to use:**

- User no longer uses a provider account

## Before you start

- **[Model API key rules](./overview.md#model-api-key-rules)** — A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

1. Open **Settings → Model API Keys** and check the **Pipelines** column for the key. If pipelines still use it, switch them to another key first with [Create, edit and publish a new version](../pipeline/update.md).
2. Open the row's menu (…) and choose **Delete**.
3. In **Delete AI Model API Key?**, click **Delete API Key**.
