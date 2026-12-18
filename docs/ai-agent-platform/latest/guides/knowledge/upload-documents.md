---
title: "Upload documents to a knowledge base"
description: "Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically."
id: upload-documents
sidebar_label: "Upload documents to a knowledge base"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Upload documents to a knowledge base

Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.

**Required permissions:** IT Operator

## Before you start

- **[File formats and sizes for knowledge base uploads](../../reference/knowledge/upload-files.md)**\
  Only supported document and image formats are accepted; at most 50 MB per document and 3.75 MB per image.

## Steps

1. In Control Room, open **Knowledge Bases** and click the knowledge base to add documents to.
2. On the detail page, click **Upload**.

   ![Knowledge base detail page: Documents table with Size, Status, Source Type, Last Sync; the Synchronize and Upload buttons are highlighted](/static/img/ai-agent-platform/control-room/knowledge-detail.webp)
3. Choose one or more files and click **Upload**. The system shows "Documents uploaded and ingestion started".
4. Watch the documents' **Status** column until it shows "Synced".

## Failure handling

- A "Failed" document: click **Synchronize** to process it again ([sync](sync.md)).

## Preparation guides

- [Create a knowledge base](create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).

## Result

- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Add data to a knowledge base](overview.md) — Load documents into a knowledge base by uploading files, from Google Drive or by crawling the web, then sync.
- [Add a data source to a knowledge base](add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.
