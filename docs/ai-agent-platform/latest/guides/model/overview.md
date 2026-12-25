---
title: "AI models"
description: "Guides for AI models."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# AI models

Guides for AI models.

## Add an AI model (chat or embedding)

Declare a specific AI model of a provider so it can be chosen in an agent, a workflow or a knowledge base.

**When to use:**

- User wants an agent to use a model that is not in the list yet
- A knowledge base needs an embedding model for the Indexer step

Agents can only choose Text to text models. Knowledge bases and vector stores need Text embedding models.

- [Add an AI model to a provider](add-model.md) — Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.

## Connect an AI model provider

Add a provider such as OpenAI with its API key, so agents and knowledge bases can call AI models.

**When to use:**

- User wants to use models from OpenAI, Anthropic, Google… in the system
- An agent or knowledge base says there is no model to choose

Every AI model belongs to a provider. The provider holds the credential (API key) used to call its models.

- [Add an AI model provider](add-provider.md) — Create an AI model provider (for example OpenAI) and attach an API key to it.

## Other tasks

- [Create a new credential in the provider form](create-provider-credential.md) — Enter the API key while creating the provider; the system creates a new credential and attaches it to the provider.
- [Choose an existing credential for the provider](use-existing-credential.md) — Attach a saved API key credential to the AI model provider.
