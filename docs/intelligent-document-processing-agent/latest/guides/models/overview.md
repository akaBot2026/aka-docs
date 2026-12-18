---
title: "AI models"
description: "Connect your own AI provider accounts and custom models."
id: overview
sidebar_label: "AI models"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# AI models

Connect your own AI provider accounts and custom models.

## Pages in this section

- [Add a model API key](./add-api-key.md) — Models from external providers need an API key saved under Model API Keys. The built-in Default Internal Model works without one.
- [Replace a model API key](./replace-api-key.md) — Replacing the key in place keeps every pipeline that uses it working.
- [Delete a model API key](./delete-api-key.md) — Keys still used by a pipeline must be replaced in those pipelines first.
- [Add a custom model](./add-custom-model.md) — Custom models let your organization use a provider's model as soon as it is released.

## Model API key rules

- Supported providers: Google Gemini, OpenAI, DeepSeek, Anthropic, FPT AI and OpenRouter.
- The key is at least 8 characters. The name is 1–200 characters and must be unique in your organization, ignoring case ('API Key with name "X" already exists').
- The key must pass **Test Connection** before it can be saved, and it is tested again on save. Invalid keys are rejected ("API Key Is Invalid"). FPT AI keys can be saved without the test.
- A key that is still used by a pipeline cannot be deleted: 'Cannot delete "X": still used by pipeline(s) … Switch those pipelines to a different credential first.'
