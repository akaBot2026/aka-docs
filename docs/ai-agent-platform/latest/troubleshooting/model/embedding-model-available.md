---
title: "An embedding model exists"
description: "At least one \"Text embedding\" model exists, for use by knowledge bases and vector stores."
id: embedding-model-available
sidebar_label: "An embedding model exists"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# An embedding model exists

At least one "Text embedding" model exists, for use by knowledge bases and vector stores.

**Check:** In Studio, open Model Providers → Models; at least one model is tagged with the type "Text embedding".

If there is none, the model picker in the knowledge base's Indexer step is empty, and saving shows "Please select an
embedding model for the Indexer step".

## How to resolve this

- [Add an AI model to a provider](../../guides/model/add-model.md) — Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.

## Used in these guides

- [Create a knowledge base](../../guides/knowledge/create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).
- [Add an AI model to a provider](../../guides/model/add-model.md) — Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.
- [Create a vector store](../../guides/storage/create-vector-store.md) — Create a vector store with a parse type, chunking and embedding model to index content.
