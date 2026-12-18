---
title: "Add content to a vector store"
description: "Add a piece of text or a file to a vector store to index it."
id: add-vector-item
sidebar_label: "Add content to a vector store"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Add content to a vector store

Add a piece of text or a file to a vector store to index it.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Storage**, the **Vector stores** tab, and click the vector store name.
2. Click **Add**.

   ![Item list of a vector store: table of Source, Status (Completed, Extract Failed), Created Date, Error; the Add button is highlighted](/static/img/ai-agent-platform/control-room/storage-vector.webp)
3. In the **Add Vector Item** dialog, choose the **Source**. For **Content**, type the text, or upload a text file (.txt, .md, .json, .csv…) to fill in the content. For **File**, choose any file.

   ![Add Vector Item dialog: Source (Content or File) set to Content, text file upload area, Content field, Cancel and Save buttons](/static/img/ai-agent-platform/control-room/vector-item-dialog.webp)
4. Click **Save**. The message "Vector item created successfully." appears.
5. Wait for the **Status** column to change to "Completed".

## Failure handling

- "Please enter content before continuing." or "Please select a file before continuing.": fill in the chosen source.
- A failed status: read the **Error** column, fix the file and add it again.

## Prerequisite checks

- [A vector store exists](../../troubleshooting/storage/vector-store-exists.md) — At least one vector store exists to add content to.

## Result

- [Vector items are processed](../../troubleshooting/storage/vector-items-ready.md) — The items in the vector store have been chunked and embedded, and have the status Completed.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Index content in a vector store](overview.md) — Create a vector store, add text or files, and try a semantic search on that content.
- [Vector items are processed](../../troubleshooting/storage/vector-items-ready.md) — The items in the vector store have been chunked and embedded, and have the status Completed.
