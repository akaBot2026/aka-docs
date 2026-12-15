---
title: "Remove a model API key"
description: "Delete an AI provider key that is no longer needed."
id: delete-api-key
sidebar_label: "Remove a model API key"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Remove a model API key

**When to use:**

- User no longer uses a provider account

Keys still used by a pipeline must be replaced in those pipelines first.

## Ways to do this

- [Delete a model API key](how-to/delete-api-key.md) — Delete a model API key that no pipeline uses any more.

## Before you start

- **[Model API key rules](../../reference/models/api-key-rules.md)**\
  A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it.

## Steps

[Delete a model API key](how-to/delete-api-key.md)

1. Open **Settings → Model API Keys** and check the **Pipelines** column for the key. If pipelines still use it, switch them to another key first with [Create, edit and publish a new version](../pipeline/how-to/update-version.md).
2. Open the row's menu (…) and choose **Delete**.
3. In **Delete AI Model API Key?**, click **Delete API Key**.
