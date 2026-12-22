---
title: "Design and save an agent version"
description: "Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template."
id: design-and-save
sidebar_label: "Design and save an agent version"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Design and save an agent version

Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template.

**Required permissions:** Developer

## Before you start

- **[Agent name and version rules](../../reference/agent/versioning.md)**\
  Agent names are unique, the Runbook is required, and every save needs a semver version greater than the current one.

## Steps

1. In Studio, open **Agents Builder** and click the agent card to open the **Design** tab.

   ![Agent Design tab: Name, Description, Runbook, Model, Logo, Tags, Actions, Input Parameters, Configurations, Code Interpreter; the Save button is highlighted](/static/img/ai-agent-platform/studio/agent-design.webp)
2. Enter the **Runbook**: what the agent must do, the expected result and the steps. You can click **Generate Runbook** or **Refine Runbook** for AI help.
3. Choose the **Model** (only Text to text models are shown).
4. Optional: add actions and other settings. Conversational agents also have **Welcome Message**, **Quick Tips** and **Attachments**; worker agents also have triggers and structured output.
5. Click **Save**.
6. In the **Save Agent** dialog, check the **New Version** (incremented automatically) and enter the **Changelog**.
7. Click **Save Changes**. The system shows "Agent saved successfully".

## Failure handling

- **Save Changes** is disabled: the form still has errors, for example a missing Runbook or a version that is not
  greater than the current one ([rules](../../reference/agent/versioning.md)).
- No model to choose: [add an AI model](../model/add-model.md).

## Preparation guides

- [Create a new agent](create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.

## Prerequisite checks

- [A text AI model exists](../../troubleshooting/model/text-model-available.md) — At least one "Text to text" model exists, so it can be chosen under Model when designing an agent.

## Result

- [An agent template is available to deploy](../../troubleshooting/deploy/template-available.md) — The agent or workflow has been saved as a version (published) in Studio, so it appears in Agent Templates in Control Room.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [Add a Knowledge Base parameter to an agent](../knowledge/add-parameter.md) — In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base.
- [An agent template is available to deploy](../../troubleshooting/deploy/template-available.md) — The agent or workflow has been saved as a version (published) in Studio, so it appears in Agent Templates in Control Room.
