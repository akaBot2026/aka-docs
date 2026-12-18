---
title: "Add a Knowledge Base parameter to an agent"
description: "In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base."
id: add-parameter
sidebar_label: "Add a Knowledge Base parameter to an agent"
sidebar_position: 9
displayed_sidebar: aiAgentPlatformSidebar
---

# Add a Knowledge Base parameter to an agent

In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base.

**Required permissions:** Developer

## Steps

1. In Studio, open **Agents Builder**, click the agent and open the **Design** tab.
2. Under **Configurations**, click **Add Item**.

   ![Agent Configurations dialog: list of configuration items (for example knowledge_base with the Sales policy knowledge base) and the Add Item button highlighted](/static/img/ai-agent-platform/studio/agent-config-dialog.webp)
3. In the **Add Item** dialog, enter the **Name** and **Display Name**, set the **Type** to **Knowledge Base**, and turn on **Required** if needed.

   ![Add item form in the Configurations dialog: Knowledge Base type highlighted, Required and Hidden checkboxes, Name, Value, an extra section with Display Name, Group Name, Description; Cancel and Save buttons](/static/img/ai-agent-platform/studio/agent-config-knowledge-item.webp)
4. Save the item, then [save an agent version](../agent/design-and-save.md) to update the agent template.

## Preparation guides

- [Create a new agent](../agent/create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.

## Result

- [The agent has a Knowledge Base parameter](../../troubleshooting/knowledge/parameter-defined.md) — In Studio, the agent's Configurations section has a Knowledge Base parameter, so a knowledge base can be chosen at deployment.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [The agent has a Knowledge Base parameter](../../troubleshooting/knowledge/parameter-defined.md) — In Studio, the agent's Configurations section has a Knowledge Base parameter, so a knowledge base can be chosen at deployment.
