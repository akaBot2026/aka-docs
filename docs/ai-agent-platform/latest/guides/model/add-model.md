---
title: "Add an AI model to a provider"
description: "Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider."
id: add-model
sidebar_label: "Add an AI model to a provider"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Add an AI model to a provider

Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.

**Required permissions:** Developer

## Before you start

- **[AI provider and model rules](../../reference/model/naming.md)**\
  Provider names and model names must be unique; model names cannot contain spaces; embedding models need dimensions.

## Steps

1. In Studio, open **Model Providers → Providers** and click the provider card.
2. On the provider's model list, click **Create Model**.

   ![AI model list of a provider: model cards with type Text to text or Text embedding; the Create Model button is highlighted](/static/img/ai-agent-platform/studio/model-list.webp)
3. Enter the **Model Name** exactly as the provider's model code (for example "gpt-4o-mini", no spaces) and the **Display Name**.
4. Choose the **Type** (several are allowed; the default is "Text to text"). The types are: Text to text, Text embedding,
   Rerank, Image to text, Video to text, Text to image, Image to image, Text to video, Speech to text, Speech to speech.
   Usually choose "Text to text" for chat models and "Text embedding" for knowledge bases. For Text embedding, enter
   the **Dimensions** (for example 1536).
5. Optional: enter a **Description**, **Tags**, and the **Performance & Cost** section (price per 1M, **Context Window**,
   **Speed**).
6. Click the save button (enabled only when the form is valid). The system shows "Model created".

## Failure handling

- "Model already exists": a model with the same name already exists in this provider.
- "Invalid model data": check the required fields ([rules](../../reference/model/naming.md)).

## Prerequisite checks

- [The AI model provider has authentication configured](../../troubleshooting/model/provider-has-credential.md) — The AI model provider has an API key credential attached, so its models can be called.

## Result

- [A text AI model exists](../../troubleshooting/model/text-model-available.md) — At least one "Text to text" model exists, so it can be chosen under Model when designing an agent.
- [An embedding model exists](../../troubleshooting/model/embedding-model-available.md) — At least one "Text embedding" model exists, for use by knowledge bases and vector stores.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [An embedding model exists](../../troubleshooting/model/embedding-model-available.md) — At least one "Text embedding" model exists, for use by knowledge bases and vector stores.
- [A text AI model exists](../../troubleshooting/model/text-model-available.md) — At least one "Text to text" model exists, so it can be chosen under Model when designing an agent.
