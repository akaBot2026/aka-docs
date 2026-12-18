---
title: "Knowledge base documents are synced"
description: "The knowledge base has documents with the status Synced, so agents can look up their content."
id: documents-synced
sidebar_label: "Knowledge base documents are synced"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Knowledge base documents are synced

The knowledge base has documents with the status Synced, so agents can look up their content.

**Check:** In Control Room, open Knowledge Bases → the knowledge base; in the documents table, the Status column shows "Synced".

"Pending" and "In Progress" mean the pipeline has not finished. "Failed" means the document needs to be synced again.
"INVALID" means the web page could not be crawled (Web source); check the error, fix the source and sync again.

## How to resolve this

- [Upload documents to a knowledge base](../../guides/knowledge/upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
- [Sync a knowledge base](../../guides/knowledge/sync.md) — Fetch new data from the sources or reprocess all documents of a knowledge base.

## Used in these guides

- [Choose a knowledge base for a deployed agent](../../guides/knowledge/attach-to-agent.md) — Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.
- [Sync a knowledge base](../../guides/knowledge/sync.md) — Fetch new data from the sources or reprocess all documents of a knowledge base.
- [Test a knowledge base's answers](../../guides/knowledge/test.md) — Ask the knowledge base a test question and see the answer along with the content it found.
- [Upload documents to a knowledge base](../../guides/knowledge/upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
