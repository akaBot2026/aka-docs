---
title: "Add a data source to a knowledge base"
description: "Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl."
id: add-source
sidebar_label: "Add a data source to a knowledge base"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Add a data source to a knowledge base

Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Knowledge Bases** and click the knowledge base that needs a source.
2. Choose **Manage Sources**, then click **Create**.

   ![Manage Sources page of a knowledge base: Data Sources table with Type and Status; the Create button is highlighted](/static/img/ai-agent-platform/control-room/knowledge-sources.webp)
3. Enter a **Name** for the source.
4. Where is the data? (see **Choose a method** below)
5. Click **Create**. The system shows "Knowledge source created successfully".
6. Go back to the detail page and click **Synchronize** to fetch data from the new source.

## Failure handling

- Documents on your computer do not need a source: use [Upload documents](upload-documents.md).

## Choose a method

### Where is the data?

- [Use a Google Drive folder as the source](source-google-drive.md): The documents are in a Google Drive folder
- [Crawl web pages as the source](source-web-crawl.md): The content is on web pages

## Preparation guides

- [Create a knowledge base](create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Available methods

- [Use a Google Drive folder as the source](source-google-drive.md) — Configure a Google Drive source with a linked Google account and the folder to sync.
- [Crawl web pages as the source](source-web-crawl.md) — Configure a web crawl source with a list of URLs and a maximum number of pages.

## Used in these guides

- [Add data to a knowledge base](overview.md) — Load documents into a knowledge base by uploading files, from Google Drive or by crawling the web, then sync.
