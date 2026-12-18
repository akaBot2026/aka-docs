---
title: "Create a knowledge base"
description: "Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer)."
id: create
sidebar_label: "Create a knowledge base"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a knowledge base

Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).

**Required permissions:** IT Operator

## Before you start

- **[Knowledge base pipeline requirements](../../reference/knowledge/pipeline.md)**\
  The pipeline must have an Indexer step with an embedding model; the pipeline cannot be changed and a new sync cannot start while a job is running.

## Steps

1. In Control Room, open **Knowledge Bases** and click **Create Knowledge**.

   ![Knowledge Bases page: knowledge base cards with sync status and tags; the Create Knowledge button is highlighted](/static/img/ai-agent-platform/control-room/knowledge-list.webp)
2. In the **Basic Information** step, enter the **Name**. Optional: **Tags**, **Description**. Click **Next**.

   ![Basic Information step of creating a knowledge base: Name, Tags, Description, Cancel and Next buttons](/static/img/ai-agent-platform/control-room/knowledge-create.webp)
3. In the **Pipeline** step, keep or adjust the Parser, Chunker and Transformer steps; click **Add step** to add an **Indexer** and choose the **Embedding Model**. Click **Next**.

   ![Pipeline step of a knowledge base: Parser, Chunker and Indexer steps on the left, parser settings by file type on the right, Cancel and Save buttons](/static/img/ai-agent-platform/control-room/knowledge-pipeline.webp)
4. In the **Review** step, check the details and click **Create**. The system shows "Knowledge base created" and opens the detail page.

## Failure handling

- "No embedding models found. Configure model providers first.": [add an embedding model](../model/add-model.md).

## Prerequisite checks

- [An embedding model exists](../../troubleshooting/model/embedding-model-available.md) — At least one "Text embedding" model exists, for use by knowledge bases and vector stores.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Add a data source to a knowledge base](add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
- [Upload documents to a knowledge base](upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
