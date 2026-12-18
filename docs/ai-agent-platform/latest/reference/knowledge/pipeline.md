---
title: "Knowledge base pipeline requirements"
description: "The pipeline must have an Indexer step with an embedding model; the pipeline cannot be changed and a new sync cannot start while a job is running."
id: pipeline
sidebar_label: "Knowledge base pipeline requirements"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Knowledge base pipeline requirements

The pipeline must have an Indexer step with an embedding model; the pipeline cannot be changed and a new sync cannot start while a job is running.

**Requirement level:** Required

- **Name** is required (1–255 characters); the description is at most 2000 characters.
- The pipeline needs an **Indexer** step: "Please add Indexer step to complete the pipeline".
- The Indexer needs an **Embedding Model**: "Please select an embedding model for the Indexer step".
- The pipeline cannot be changed while a job is running ("Cannot update pipeline while an ingression job is active").
- A new sync cannot start before the previous job finishes; click **Cancel sync** first.

## Used in these guides

- [Create a knowledge base](../../guides/knowledge/create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).
- [Sync a knowledge base](../../guides/knowledge/sync.md) — Fetch new data from the sources or reprocess all documents of a knowledge base.
