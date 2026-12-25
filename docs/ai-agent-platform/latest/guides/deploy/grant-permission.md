---
title: "Grant access to an agent"
description: "Allow users, teams or external systems (API keys) to use a deployed agent."
id: grant-permission
sidebar_label: "Grant access to an agent"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Grant access to an agent

Allow users, teams or external systems (API keys) to use a deployed agent.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **My Agents**, click **View** on the agent's row and open the **Permissions** tab.

   ![Permissions tab of a deployed agent: table of Agent, User, Team, External System, Permission; Add button](/static/img/ai-agent-platform/control-room/my-agent-permissions.webp)
2. Click **Add**.
3. In the **Add Permission** dialog, choose the type: **User**, **Team** or **External System** (for API keys).
4. Pick a user under **Select a user** or a team under **Select a team**.
5. Click **Add**. The system shows "Created successfully".

## Failure handling

- "Please select a user" / "Please select a team": nothing has been selected.
- Note: once the agent has at least one permission, people who are not in the list no longer see the agent.

## Result

- [The user has access to the agent](../../troubleshooting/deploy/agent-accessible.md) — The user is allowed to use the agent, because the agent has no access limits or the user (or their team) is in the Permissions tab.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Create an API key](../integration/create-api-key.md) — Create a scoped API key for an external system to call the platform's API.
- [The user has access to the agent](../../troubleshooting/deploy/agent-accessible.md) — The user is allowed to use the agent, because the agent has no access limits or the user (or their team) is in the Permissions tab.
