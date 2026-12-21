---
title: "Storage"
description: "Guides for Storage."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Storage

Guides for Storage.

## Manage files in Storage

Upload files, find and download files created by users or agents, and delete files you no longer need.

**When to use:**

- You need to find a file an agent received or produced, for example an invoice from an email
- You need to clean up old files or make files expire automatically

Each file records who it was **Uploaded By** and **Handled By**: a user, an agent or a knowledge base.

- [Upload a file to Storage](upload-file.md) — Upload a file to Storage and set its expiration.
- [Find, view and download files](find-file.md) — Filter files by who uploaded or handled them, view the details and download the file.
- [Delete files from Storage](delete-files.md) — Delete one file or several selected files from Storage.

## Index content in a vector store

Create a vector store, add text or files, and try a semantic search on that content.

**When to use:**

- You need a separate vector index, temporary or with an expiry, outside the knowledge bases
- You need to check that embedded content returns the right chunks in a search

For agents that answer from company documents, a [knowledge base](../knowledge/create.md) is usually the better choice.

- [Create a vector store](create-vector-store.md) — Create a vector store with a parse type, chunking and embedding model to index content.
- [Add content to a vector store](add-vector-item.md) — Add a piece of text or a file to a vector store to index it.
- [Test search in a vector store](test-vector-store.md) — Ask a question to see which content chunks the vector store returns.
