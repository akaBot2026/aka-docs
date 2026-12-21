---
title: "AI provider and model rules"
description: "Provider names and model names must be unique; model names cannot contain spaces; embedding models need dimensions."
id: naming
sidebar_label: "AI provider and model rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# AI provider and model rules

Provider names and model names must be unique; model names cannot contain spaces; embedding models need dimensions.

**Requirement level:** Required

Providers:

- **Name** is required ("Name is required"). The **Provider ID** is generated from the name; a duplicate shows
  "Provider … already exists in shared models".

AI models:

- **Model Name** is required and cannot contain spaces ("Model name must not contain spaces").
- **Display Name** is required. Choose at least one **Type** ("At least one model type is required").
- The **Text embedding** type needs **Dimensions** greater than 0 ("Dimensions are required for TEXT_EMBEDDING model types").
- Prices cannot be negative.
- A duplicate model name within the same provider: "Model already exists".
- The **Model Name** cannot be changed after the model is created.

## Used in these guides

- [Add an AI model to a provider](../../guides/model/add-model.md) — Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.
- [Add an AI model provider](../../guides/model/add-provider.md) — Create an AI model provider (for example OpenAI) and attach an API key to it.
