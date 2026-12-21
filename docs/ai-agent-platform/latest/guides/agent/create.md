---
title: "Create a new agent"
description: "Create an agent as a draft, choose conversational or worker type, then open the design page."
id: create
sidebar_label: "Create a new agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a new agent

Create an agent as a draft, choose conversational or worker type, then open the design page.

**Required permissions:** Developer

## Before you start

- **[Agent name and version rules](../../reference/agent/versioning.md)**\
  Agent names are unique, the Runbook is required, and every save needs a semver version greater than the current one.

## Steps

1. In Studio, open **Agents Builder** and click **Create**.

   ![Agents page in Studio: agent cards with type, status and version; the Create button at the top right is highlighted](/static/img/ai-agent-platform/studio/agent-list.webp)
2. In the **Create New Agent** dialog, enter a **Name** (for example "Work planner"). Optional: **Description**, **Tags**, **Logo**.

   ![Create New Agent dialog: Name, Description, Tags, Logo, Agent Type (Conversational agent or Worker agent), Cancel and Create buttons](/static/img/ai-agent-platform/studio/agent-create-dialog.webp)
3. Choose the **Agent Type**: **Conversational agent** (chats with users) or **Worker agent** (runs tasks automatically).
4. For a Worker agent, choose the **Agent Mode**: **Single Agent** or **Multi-Agent**.
5. Click **Create**. The system shows "Agent created successfully" and opens the **Agent Designer** page.

## Failure handling

- "Failed to create agent: …": usually a duplicate name ([rules](../../reference/agent/versioning.md)).

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [Design and save an agent version](design-and-save.md) — Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template.
- [Test an agent](test.md) — Run the agent directly in Studio and see the result in the Debug tab before deployment.
- [Add a Knowledge Base parameter to an agent](../knowledge/add-parameter.md) — In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base.
