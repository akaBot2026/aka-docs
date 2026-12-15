---
title: "A valid model API key exists"
description: "Your organization has a saved API key for the AI provider you want to use, with status Valid."
id: api-key-valid
sidebar_label: "A valid model API key exists"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# A valid model API key exists

**Check:** Open Settings → Model API Keys and check that a key for the provider is listed with status Valid.

Needed only for models from a custom provider. The built-in Default Internal Model needs no API key.

## How to resolve

- [Add a model API key](../../guides/models/how-to/add-api-key.md) — Save an API key for an AI provider (Gemini, OpenAI, DeepSeek, Anthropic, FPT AI, OpenRouter) so pipelines can use its models.

## Used in these guides

- [Add a custom model](../../guides/models/how-to/add-custom-model.md) — Add a model that a provider released after the built-in catalog so pipelines can use it right away.
- [Create a pipeline with the wizard](../../guides/pipeline/how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
- [Generate a pipeline from sample documents](../../guides/pipeline/how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
