---
title: "Create a credential"
description: "Create a credential (for example an API key) in Studio so the system can connect to an external service."
id: create
sidebar_label: "Create a credential"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a credential

Create a credential (for example an API key) in Studio so the system can connect to an external service.

**Required permissions:** Developer

## Before you start

- **[Credential rules](../../reference/credential/rules.md)**\
  Credential names must be unique, the type cannot be changed after creation, and system-managed credentials are read-only.

## Steps

1. In Studio, open **Credentials** and click **Add Credential**.

   ![Credentials page: table of Name, Id, Credential Type, Managed; the Add Credential button is highlighted](/static/img/ai-agent-platform/studio/credential-list.webp)
2. In the **Create Credential** dialog, choose the **Credential Type**.

   ![Create Credential dialog: Credential Type, Name, Cancel and Create buttons](/static/img/ai-agent-platform/studio/credential-dialog.webp)
3. Enter a **Name** (for example "OpenAI Production Key").
4. Fill in the fields of the chosen credential type (for example the API key).
5. Click **Create**. The system shows "Credential created successfully!".

## Failure handling

- "Credential with name … already exists": choose another name ([rules](../../reference/credential/rules.md)).
- To edit: click the pencil icon **Edit**, change the details, then click **Update**. The type cannot be changed.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [Create a credential connection](../integration/create-connection.md) — Link a specific account (for example Google) based on a credential, and authorize it if it uses OAuth.
