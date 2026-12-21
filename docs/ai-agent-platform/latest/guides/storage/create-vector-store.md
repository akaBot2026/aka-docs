---
title: "Create a vector store"
description: "Create a vector store with a parse type, chunking and embedding model to index content."
id: create-vector-store
sidebar_label: "Create a vector store"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a vector store

Create a vector store with a parse type, chunking and embedding model to index content.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Storage**, the **Vector stores** tab, and click **Create vector store**.

   ![Vector stores tab of Storage: table of Name, Description, Parse type, Chunking, Embedding model; the Create vector store button is highlighted](/static/img/ai-agent-platform/control-room/vector-stores.webp)
2. Enter the **Name** and a **Description** (optional).

   ![Create vector store dialog: Name, Description, Parse type, Chunk type, Chunk size 500, Chunk overlap 50, Embedding model, Dimensions 1536, Expiration; Close and Create vector store buttons](/static/img/ai-agent-platform/control-room/vector-store-dialog.webp)
3. Choose the **Parse type**: **Default**, or **Model** and then the model that reads images.
4. Enter the **Chunk size** (default 500) and **Chunk overlap** (default 50).
5. Choose the **Embedding model** and **Dimensions** (default 1536).
6. Choose the **Expiration** and click **Create vector store**. The message "Created vector store" appears.

## Failure handling

- The **Embedding model** list is empty: add an embedding model in Studio first.

## Good to know

- **[Expiration of files and vector stores](../../reference/storage/expiration.md)**\
  Files and vector stores can expire automatically after a number of hours or days, counted from creation or from the last activity.

## Prerequisite checks

- [An embedding model exists](../../troubleshooting/model/embedding-model-available.md) — At least one "Text embedding" model exists, for use by knowledge bases and vector stores.

## Result

- [A vector store exists](../../troubleshooting/storage/vector-store-exists.md) — At least one vector store exists to add content to.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Index content in a vector store](overview.md) — Create a vector store, add text or files, and try a semantic search on that content.
- [A vector store exists](../../troubleshooting/storage/vector-store-exists.md) — At least one vector store exists to add content to.
