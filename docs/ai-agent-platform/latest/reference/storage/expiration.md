---
title: "Expiration of files and vector stores"
description: "Files and vector stores can expire automatically after a number of hours or days, counted from creation or from the last activity."
id: expiration
sidebar_label: "Expiration of files and vector stores"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Expiration of files and vector stores

Files and vector stores can expire automatically after a number of hours or days, counted from creation or from the last activity.

**Requirement level:** Good to know

- **Expiration** has three modes: **Never expire** (default), **Expires after creation** and **Expires after last
  activity**.
- For the last two modes, enter a number (at least 1, default 30) and choose **Hours** or **Days**.
- The **Expires At** column shows when it expires; "-" means it never expires.

## Used in these guides

- [Create a vector store](../../guides/storage/create-vector-store.md) — Create a vector store with a parse type, chunking and embedding model to index content.
- [Upload a file to Storage](../../guides/storage/upload-file.md) — Upload a file to Storage and set its expiration.
