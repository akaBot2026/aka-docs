---
title: "Sync a knowledge base"
description: "Fetch new data from the sources or reprocess all documents of a knowledge base."
id: sync
sidebar_label: "Sync a knowledge base"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# Sync a knowledge base

Fetch new data from the sources or reprocess all documents of a knowledge base.

**Required permissions:** IT Operator

## Before you start

- **[Knowledge base pipeline requirements](../../reference/knowledge/pipeline.md)**\
  The pipeline must have an Indexer step with an embedding model; the pipeline cannot be changed and a new sync cannot start while a job is running.

## Steps

1. In Control Room, open **Knowledge Bases** and click the knowledge base to sync.
2. Click **Synchronize** and choose: **Sync all source**, **Sync specific source** (choose the source), or **Fresh Ingestion** to reprocess from scratch.
3. Watch the documents' **Status** column until it shows "Synced".

## Failure handling

- To stop: click **Cancel sync** and confirm. All pending or running sync jobs are cancelled.

## Result

- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Add data to a knowledge base](overview.md) — Load documents into a knowledge base by uploading files, from Google Drive or by crawling the web, then sync.
- [Upload documents to a knowledge base](upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.
