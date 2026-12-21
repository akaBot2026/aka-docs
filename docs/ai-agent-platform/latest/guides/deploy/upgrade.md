---
title: "Upgrade an agent to the template's latest version"
description: "Move a deployed agent to the template's latest version after the agent is saved again in Studio."
id: upgrade
sidebar_label: "Upgrade an agent to the template's latest version"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Upgrade an agent to the template's latest version

Move a deployed agent to the template's latest version after the agent is saved again in Studio.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **My Agents**. An agent with a new version shows the badge "Update \{version\}".

   ![My Agents page: table of deployed agents with Status, Type, Version; an Update 1.1.0 badge on the row with a new version](/static/img/ai-agent-platform/control-room/my-agents.webp)
2. On the agent's row, click the **three dots** and choose **Upgrade to \{version\}** (or click the
   **Update \{version\}** badge in the Version column).
3. In the **Upgrade Agent Version** dialog, choose the version under **Select version** and click **Continue Upgrade**.
4. On the **Agent Upgrade** page, check the public **Configurations** and the configuration sections, then click **Create Agent** at the bottom of the page (this button performs the upgrade; it does not create a new agent). The system shows "Upgrade my agent successfully!" and opens the agent's detail page.

   ![Agent Upgrade page: Name, Version, Description, public Configurations with the Knowledge Base parameter, Tags, Guardrail, Cancel and Create Agent buttons](/static/img/ai-agent-platform/control-room/upgrade-form.webp)

## Failure handling

- No version upgrade item: the template has no version newer than the running one.
- "Failed to upgrade my agent": try again later; see the [impact of upgrading](../../reference/deploy/change-impact.md).

## Good to know

- **[Impact of upgrading, reconfiguring or deleting an agent](../../reference/deploy/change-impact.md)**\
  Upgrading, reconfiguring or deleting a deployed agent can affect running tasks; deleting can take up to 5 minutes.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Choose a knowledge base for a deployed agent](../knowledge/attach-to-agent.md) — Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.
