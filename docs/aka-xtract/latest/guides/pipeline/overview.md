---
title: "Pipelines"
description: "Create a pipeline that classifies documents and extracts their fields, test it, publish new versions, copy or delete it."
id: overview
sidebar_label: "Pipelines"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Pipelines

Create a pipeline that classifies documents and extracts their fields, test it, publish new versions, copy or delete it.

## Pages in this section

- [Create a pipeline](./create.md) — A pipeline defines how Intelligent Document Processing Agent classifies a document and which fields it extracts. Create it with AI from sample documents, or configure every stage yourself, then publish it.
- [Test a draft](./test.md) — Test runs process a sample document with the draft configuration and never send webhooks. They use a free test allowance (20 pages per 24 hours by default), not the extraction quota.
- [Publish a new version](./update.md) — Published versions never change. To change a pipeline, create a draft, edit it, and publish it as a new version.
- [Copy, import and export](./copy.md) — Clone copies the latest published version within your organization. Export and import move the configuration as a JSON file, for example between environments. Neither copies correction memory.
- [Delete a pipeline](./delete.md) — Deleting a pipeline cannot be undone. Its versions are deleted and related processing jobs, documents, and stored files are cleaned up asynchronously.

## Pipeline validation rules

The wizard checks these before you can continue:

- Add at least one document type under **Classification**. If **Classify pages by document type** is off, the pipeline can have only one type.
- Document type keys are case-insensitively unique and can contain only letters, digits, underscores, and hyphens. When classification is on, `other` is reserved for pages that match no type.
- Auto-generated classification requires a **How to recognise it** hint for each type. A custom classifier needs both a **Classification Prompt** and a valid **Classification JSON Schema**.
- Under **Extraction Mappings**, configure an **Extraction Prompt** and at least one field for each type.
- An AI Model must be selected ("Select a model to continue.").
- Confidence Threshold must be between 0 and 100.

The server checks again when you publish:

- Pipeline Name is required, at most 200 characters, and must be unique in your organization ("Pipeline name "X" already exists").
- Description is at most 500 characters.
- Every Extraction Mapping needs a Document Type Key and an Extraction Prompt. Document Type Keys must be unique (case-insensitive).
- Each JSON Schema must be a valid JSON object.

When a check fails, the server rejects the request with "Pipeline definition is invalid" (HTTP 422, code INVALID_PIPELINE_DEFINITION). Fix the fields shown and publish again.
