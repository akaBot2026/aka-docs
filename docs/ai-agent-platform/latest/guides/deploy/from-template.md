---
title: "Deploy an agent from a template"
description: "Create a running agent in My Agents from a published agent template, with its configuration and guardrail."
id: from-template
sidebar_label: "Deploy an agent from a template"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Deploy an agent from a template

Create a running agent in My Agents from a published agent template, with its configuration and guardrail.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Agent Templates** and find the template with the **Search** box.

   ![Agent Templates page: table of templates with Current Version, Template Type, Agent Type; Search box and tag filter](/static/img/ai-agent-platform/control-room/agent-templates.webp)
2. Click the rocket icon on the template's row, or open the template and click **Deploy**.

   ![Agent template detail page: Agent Type, Type, Version, Tags, creator; the Deploy button is highlighted](/static/img/ai-agent-platform/control-room/template-detail.webp)
3. Enter a **Name** (for example "Customer Support"), choose the **Version** and enter a **Description**.

   ![Deploy agent page: Name, Version, Description, public Configurations with the Knowledge Base parameter, Tags, Guardrail, Cancel and Create Agent buttons](/static/img/ai-agent-platform/control-room/deploy-form.webp)
4. Fill in the public **Configurations**: the parameters the agent needs, for example a knowledge base for a Knowledge Base parameter.
5. Optional: add **Tags** and fill in the **Configurations** section.
6. For a conversational agent, choose a **Guardrail** if you need to block inappropriate content.
7. Click **Create Agent**. The system opens the agent's detail page in **My Agents**.

## Failure handling

- A workflow shows "Some fields are not configured. Please double-check before creating.": you can still create it, but
  the agent may fail when it runs. Fill in all fields.
- The template is not listed: the agent or workflow has not been saved as a version in Studio
  ([An agent template is available to deploy](../../troubleshooting/deploy/template-available.md)).
- Toast "Failed to create my agent": try again; make sure a **Version** is selected.

## Good to know

- **[Impact of upgrading, reconfiguring or deleting an agent](../../reference/deploy/change-impact.md)**\
  Upgrading, reconfiguring or deleting a deployed agent can affect running tasks; deleting can take up to 5 minutes.

## Prerequisite checks

- [An agent template is available to deploy](../../troubleshooting/deploy/template-available.md) — The agent or workflow has been saved as a version (published) in Studio, so it appears in Agent Templates in Control Room.

## Optional preparation

- [An enabled guardrail exists](../../troubleshooting/guardrail/exists.md) — At least one guardrail has been created and is Enabled, so it can be chosen when deploying a conversational agent.

## Result

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Create a guardrail](../guardrail/create.md) — Create a guardrail that blocks denied topics, harmful content, words and sensitive information for conversational agents.
- [Choose a knowledge base for a deployed agent](../knowledge/attach-to-agent.md) — Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.
- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.
