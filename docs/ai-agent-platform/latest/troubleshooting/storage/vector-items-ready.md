---
title: "Vector items are processed"
description: "The items in the vector store have been chunked and embedded, and have the status Completed."
id: vector-items-ready
sidebar_label: "Vector items are processed"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Vector items are processed

The items in the vector store have been chunked and embedded, and have the status Completed.

**Check:** In Storage › Vector stores, open the vector store; the item's Status column shows "Completed".

The item list refreshes every 3 seconds until every item is completed or failed. A failed item has a status such as
"Extract Failed", and the reason is in the **Error** column.

## How to resolve this

- [Add content to a vector store](../../guides/storage/add-vector-item.md) — Add a piece of text or a file to a vector store to index it.

## Used in these guides

- [Add content to a vector store](../../guides/storage/add-vector-item.md) — Add a piece of text or a file to a vector store to index it.
- [Test search in a vector store](../../guides/storage/test-vector-store.md) — Ask a question to see which content chunks the vector store returns.
