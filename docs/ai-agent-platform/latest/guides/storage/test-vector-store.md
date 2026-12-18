---
title: "Test search in a vector store"
description: "Ask a question to see which content chunks the vector store returns."
id: test-vector-store
sidebar_label: "Test search in a vector store"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# Test search in a vector store

Ask a question to see which content chunks the vector store returns.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Storage**, the **Vector stores** tab, and click the vector store name.
2. Open the menu next to **Add** and choose **Test**.
3. In the **Test Vector** dialog, type a question and press Enter. The closest matching chunks are shown as the answer.

   ![Test Vector dialog: a question about the return policy and the matching content chunk returned; message box, send button and clear button](/static/img/ai-agent-platform/control-room/vector-test.webp)

## Failure handling

- "No response received": no chunk is close enough. Add content or ask a different question.

## Prerequisite checks

- [Vector items are processed](../../troubleshooting/storage/vector-items-ready.md) — The items in the vector store have been chunked and embedded, and have the status Completed.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Index content in a vector store](overview.md) — Create a vector store, add text or files, and try a semantic search on that content.
