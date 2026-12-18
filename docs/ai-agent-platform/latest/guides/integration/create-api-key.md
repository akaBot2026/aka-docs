---
title: "Create an API key"
description: "Create a scoped API key for an external system to call the platform's API."
id: create-api-key
sidebar_label: "Create an API key"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Create an API key

Create a scoped API key for an external system to call the platform's API.

**Required permissions:** IT Operator

## Before you start

- **[API key rules](../../reference/integration/api-key.md)**\
  An API key is shown only once when it is created; at least one scope is required; revoking and deleting cannot be undone.

## Steps

1. In Control Room, open **API Key** and click **Create API Key**.

   ![API Keys page: table of Display Name, Key ID, Scopes, Expires At, Last Used; the Create API Key button is highlighted](/static/img/ai-agent-platform/control-room/api-keys.webp)
2. Enter the **Display Name**.
3. Under **Scopes**, choose the **Resource:** (for example agent, task) and the **Permission:** (Read, Write or All), then add it. Repeat for each resource you need.
4. Optional: choose **Expires At (Optional)**.
5. Click **Create**.
6. Copy the key shown under **Your API Key** and store it somewhere safe. The key cannot be viewed again.

## Failure handling

- Lost the key: create a new key and **Revoke** the old one.
- An external system needs to call an agent: [grant](../deploy/grant-permission.md) an **External System**
  permission on that agent.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

