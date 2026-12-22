---
title: "Create a guardrail"
description: "Create a guardrail that blocks denied topics, harmful content, words and sensitive information for conversational agents."
id: create
sidebar_label: "Create a guardrail"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a guardrail

Create a guardrail that blocks denied topics, harmful content, words and sensitive information for conversational agents.

**Required permissions:** IT Operator

## Before you start

- **[Guardrail rules](../../reference/guardrail/rules.md)**\
  Guardrail names must be unique, each feature type can be added only once, and a guardrail must be enabled to take effect.

## Steps

1. In Control Room, open **Guardrails** and click **Create Guardrail**.

   ![Guardrails page: table of Name, Description, Status; the Create Guardrail button is highlighted](/static/img/ai-agent-platform/control-room/guardrail-list.webp)
2. In the **Guardrail Overview** step, enter the **Name** and **Description**, turn on **Enable this guardrail**, and enter the **Blocked Input Message** and **Blocked Output Message**. Click **Next**.

   ![Guardrail Overview step: Name, Description, Blocked Input Message, Blocked Output Message, Enable this guardrail switch, Next button](/static/img/ai-agent-platform/control-room/guardrail-new.webp)
3. In the **Features** step, click **Add Feature** and choose: **Denied Topics**, **Content Filter** (Hate, Insults, Sexual, Violence, Misconduct at Low, Medium or High strength), **Word Filter** or **Sensitive Information**.

   ![Editing a guardrail at the Overview step, with the three steps Overview, Features and Review at the top](/static/img/ai-agent-platform/control-room/guardrail-edit.webp)
4. In the **Review** step, click **Create Guardrail**.
5. Choose this guardrail under **Guardrail** when you [deploy a conversational agent](../deploy/from-template.md).

## Result

- [An enabled guardrail exists](../../troubleshooting/guardrail/exists.md) — At least one guardrail has been created and is Enabled, so it can be chosen when deploying a conversational agent.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [An enabled guardrail exists](../../troubleshooting/guardrail/exists.md) — At least one guardrail has been created and is Enabled, so it can be chosen when deploying a conversational agent.
