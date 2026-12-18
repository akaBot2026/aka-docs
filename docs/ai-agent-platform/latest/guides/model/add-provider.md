---
title: "Add an AI model provider"
description: "Create an AI model provider (for example OpenAI) and attach an API key to it."
id: add-provider
sidebar_label: "Add an AI model provider"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Add an AI model provider

Create an AI model provider (for example OpenAI) and attach an API key to it.

**Required permissions:** Developer

## Before you start

- **[AI provider and model rules](../../reference/model/naming.md)**\
  Provider names and model names must be unique; model names cannot contain spaces; embedding models need dimensions.

## Steps

1. In Studio, open **Model Providers → Providers** and click **Create**.

   ![Model Providers page: provider cards with their model count; the Create button is highlighted](/static/img/ai-agent-platform/studio/provider-list.webp)
2. In the **Create Model Provider** dialog, enter the **Name** (for example "OpenAI"). The **Provider ID** is generated from the name.

   ![Create Model Provider dialog: Name, Provider ID, Icon, Description, Credential (Select existing credential or Create Credential), credential picker, Cancel and Create buttons](/static/img/ai-agent-platform/studio/provider-dialog.webp)
3. Optional: enter an **Icon** (image URL) and a **Description**.
4. Do you already have an API key credential for this provider? (see **Choose a method** below)
5. Click **Create**. The system shows "Model provider created successfully" and opens this provider's model list.

## Failure handling

- Duplicate name: choose another name ([rules](../../reference/model/naming.md)).
- To change the credential later: the card's ⋮ menu → **Update Provider**.

## Choose a method

### Do you already have an API key credential for this provider?

- [Choose an existing credential for the provider](use-existing-credential.md): The API key is already saved in Credentials
- [Create a new credential in the provider form](create-provider-credential.md): Not yet; you want to enter the API key directly in the form

## Result

- [The AI model provider has authentication configured](../../troubleshooting/model/provider-has-credential.md) — The AI model provider has an API key credential attached, so its models can be called.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Available methods

- [Choose an existing credential for the provider](use-existing-credential.md) — Attach a saved API key credential to the AI model provider.
- [Create a new credential in the provider form](create-provider-credential.md) — Enter the API key while creating the provider; the system creates a new credential and attaches it to the provider.

## Used in these guides

- [The AI model provider has authentication configured](../../troubleshooting/model/provider-has-credential.md) — The AI model provider has an API key credential attached, so its models can be called.
