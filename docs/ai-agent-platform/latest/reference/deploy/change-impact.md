---
title: "Impact of upgrading, reconfiguring or deleting an agent"
description: "Upgrading, reconfiguring or deleting a deployed agent can affect running tasks; deleting can take up to 5 minutes."
id: change-impact
sidebar_label: "Impact of upgrading, reconfiguring or deleting an agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Impact of upgrading, reconfiguring or deleting an agent

Upgrading, reconfiguring or deleting a deployed agent can affect running tasks; deleting can take up to 5 minutes.

**Requirement level:** Good to know

- Upgrading the version: "This action may affect running tasks handled by the current agent".
- Changing the configuration can affect tasks that are running with the old configuration values. You can **Rollback**
  to the previous configuration version.
- Deleting an agent: "The deletion may take 5 minutes!".
- Stopping a task: "Pending works may be lost."

## Used in these guides

- [Edit the configuration of a deployed agent](../../guides/deploy/configure.md) — Change the configuration parameters of a running agent, save them as a new configuration version, or roll back to a previous version.
- [Deploy an agent from a template](../../guides/deploy/from-template.md) — Create a running agent in My Agents from a published agent template, with its configuration and guardrail.
- [Upgrade an agent to the template's latest version](../../guides/deploy/upgrade.md) — Move a deployed agent to the template's latest version after the agent is saved again in Studio.
