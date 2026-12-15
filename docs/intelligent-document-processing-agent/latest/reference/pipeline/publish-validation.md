---
title: "Pipeline validation rules"
description: "A pipeline version is saved or published only when its name, model, extraction mappings and approval settings are valid."
id: publish-validation
sidebar_label: "Pipeline validation rules"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Pipeline validation rules

**Requirement level:** Required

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

## Used in these guides

- [Create a pipeline with the wizard](../../guides/pipeline/how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
- [Generate a pipeline from sample documents](../../guides/pipeline/how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
- [Create, edit and publish a new version](../../guides/pipeline/how-to/update-version.md) — Create a draft from a published version, change its configuration, and publish it as a new version.
