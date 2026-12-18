---
title: "Integrations"
description: "Guides for Integrations."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Integrations

Guides for Integrations.

## Create an API key for an external system

Issue a scoped API key so another application can call the platform's API.

**When to use:**

- Another system needs to call an agent or the platform's API
- User needs to revoke or replace an old API key

An API key is shown only once. For an external system to call an agent, that agent also needs an External System permission.

- [Create an API key](create-api-key.md) — Create a scoped API key for an external system to call the platform's API.

## Receive events from other systems via webhook

Create a webhook URL so external systems can send events, for example to trigger an agent.

**When to use:**

- Another system needs to notify the platform of events over HTTP
- An agent or workflow needs to run when an external event arrives

A webhook endpoint can be chosen for a Webhook Endpoint parameter when deploying an agent.

- [Create a webhook endpoint](create-webhook.md) — Create a webhook URL so external systems can send events to the platform, with authentication and response settings.

## Link an external account

Connect a specific account (Google, Microsoft, Teams, Zalo…) for knowledge bases, actions and workflows to use.

**When to use:**

- A knowledge base needs to read documents from Google Drive
- A workflow needs to send messages through Microsoft Teams or Zalo
- An MCP action needs to authenticate with a linked account

A Credential Connection is based on a credential in Studio. OAuth accounts must be authorized after they are created.

- [Create a credential connection](create-connection.md) — Link a specific account (for example Google) based on a credential, and authorize it if it uses OAuth.
