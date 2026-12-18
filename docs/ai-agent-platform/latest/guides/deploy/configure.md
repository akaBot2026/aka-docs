---
title: "Edit the configuration of a deployed agent"
description: "Change the configuration parameters of a running agent, save them as a new configuration version, or roll back to a previous version."
id: configure
sidebar_label: "Edit the configuration of a deployed agent"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Edit the configuration of a deployed agent

Change the configuration parameters of a running agent, save them as a new configuration version, or roll back to a previous version.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **My Agents** and click **View** on the agent's row.
2. Open the **Configurations** tab and change the parameter values.

   ![Configurations tab of a deployed agent: Current version with a Rollback button, Knowledge Base parameter, Update button](/static/img/ai-agent-platform/control-room/my-agent-config.webp)
3. Click **Update**, enter the **New Version** and a description of the change, then confirm. The system shows "Updated successfully".

## Failure handling

- The new configuration causes errors: in the **Configurations** tab, click **Rollback** next to the current version,
  choose the configuration version to return to, then click **Rollback**. The system shows "Rolled back to version …".
  The rollback list only includes configuration versions saved since the latest deployment or upgrade.
- To rename or enable/disable the agent: in the **My Agents** list, click the **three dots** on the agent's row, choose
  **Edit Agent Configurations**, change the **Name** or the **Enabled** switch, then click **Save**.

## Good to know

- **[Impact of upgrading, reconfiguring or deleting an agent](../../reference/deploy/change-impact.md)**\
  Upgrading, reconfiguring or deleting a deployed agent can affect running tasks; deleting can take up to 5 minutes.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

