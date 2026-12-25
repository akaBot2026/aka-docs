---
title: "Choose a knowledge base for a deployed agent"
description: "Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab."
id: attach-to-agent
sidebar_label: "Choose a knowledge base for a deployed agent"
sidebar_position: 10
displayed_sidebar: aiAgentPlatformSidebar
---

# Choose a knowledge base for a deployed agent

Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.

**Required permissions:** IT Operator

## Steps

1. If the agent is not deployed yet, [deploy the agent](../deploy/from-template.md) and choose the knowledge base under the public **Configurations**; skip the next steps.
2. If the agent is already deployed, in Control Room open **My Agents**, click **View** on the agent's row and open the **Configurations** tab.

   ![Configurations tab of a deployed agent: Current version with a Rollback button, the Knowledge Base parameter set to Sales policy, Update button](/static/img/ai-agent-platform/control-room/my-agent-config.webp)
3. In the Knowledge Base parameter, choose the knowledge base.
4. Click **Update** and confirm the new configuration version.

## Failure handling

- No Knowledge Base parameter: the agent in Studio has no such parameter, or the running agent is on an old version; you need
  to [upgrade the agent](../deploy/upgrade.md).

## Prerequisite checks

- [The agent has a Knowledge Base parameter](../../troubleshooting/knowledge/parameter-defined.md) — In Studio, the agent's Configurations section has a Knowledge Base parameter, so a knowledge base can be chosen at deployment.
- [Knowledge base documents are synced](../../troubleshooting/knowledge/documents-synced.md) — The knowledge base has documents with the status Synced, so agents can look up their content.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

