---
title: "Create a new credential in the provider form"
description: "Enter the API key while creating the provider; the system creates a new credential and attaches it to the provider."
id: create-provider-credential
sidebar_label: "Create a new credential in the provider form"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a new credential in the provider form

Enter the API key while creating the provider; the system creates a new credential and attaches it to the provider.

## Steps

1. Under **Credential**, choose **Create Credential**.

   ![Create Model Provider dialog with Create Credential selected: Name, API Key and Base URL fields; Cancel and Create buttons](/static/img/ai-agent-platform/studio/provider-credential-create.webp)
2. Enter a **Name** for the credential and the **API Key**.
3. Optional: enter a **Base URL** if the provider uses its own API address.

## Failure handling

- The credential is created only when both the name and the API key are filled in. If either is empty, the provider
  is created without authentication.

## Used in these guides

- [Add an AI model provider](add-provider.md) — Create an AI model provider (for example OpenAI) and attach an API key to it.
