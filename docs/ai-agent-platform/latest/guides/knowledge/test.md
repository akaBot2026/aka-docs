---
title: "Test a knowledge base's answers"
description: "Ask the knowledge base a test question and see the answer along with the content it found."
id: test
sidebar_label: "Test a knowledge base's answers"
sidebar_position: 8
displayed_sidebar: aiAgentPlatformSidebar
---

# Test a knowledge base's answers

Ask the knowledge base a test question and see the answer along with the content it found.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Knowledge Bases** and click the knowledge base to test.
2. Click **Test**. The **Test Knowledge** dialog opens.

   ![Test Knowledge dialog: RAG Query checked, With metadata checkbox, Filter button, model picker (GPT-4o mini); a sample question and the model's answer; message box](/static/img/ai-agent-platform/control-room/knowledge-test-dialog.webp)
3. Choose how to test:
   - Leave **RAG Query** unchecked: the system returns the document chunks that match the question.
   - Check **RAG Query** and choose a model under **Select a model** (only Text to text models): the model writes an
     answer from the chunks it found.
4. Optional:
   - Check **With metadata** to show each document's details (source, file name…) under every result. Check it first to
     learn which fields the documents have.
   - Click **Filter** to search only documents whose metadata meets a condition: enter the field name, choose the
     comparison (=, !=, contains…) and the value. The filter still applies when **With metadata** is unchecked.
5. Type the question in the "Type your message..." box and send it.

## Failure handling

- The message box and send button are disabled: **RAG Query** is checked but no model is chosen. Choose a model under
  **Select a model**.

## Prerequisite checks

- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

