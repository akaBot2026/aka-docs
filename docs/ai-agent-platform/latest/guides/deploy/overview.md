---
title: "Deployment"
description: "Guides for Deployment."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Deployment

Guides for Deployment.

## Deploy an agent to your organization

Put an agent or workflow built in Studio into production, so users can chat with it or give it tasks.

**When to use:**

- An agent is finished in Studio and needs to be made available to users
- User wants another copy of an agent from the same template with a different configuration

Agent templates come from Studio. Deploying creates a running agent in **My Agents**; you can then
[grant access](grant-permission.md) so users see the agent in Workspace.

- [Deploy an agent from a template](from-template.md) — Create a running agent in My Agents from a published agent template, with its configuration and guardrail.

## Change the configuration of a deployed agent

Edit the configuration parameters, name or enabled state of a running agent, and roll back if needed.

**When to use:**

- A running agent needs different parameters, for example another knowledge base or credential connection
- User wants to temporarily disable an agent or return to the previous configuration

Every configuration update creates a new configuration version, so you can return to a previous version.

- [Edit the configuration of a deployed agent](configure.md) — Change the configuration parameters of a running agent, save them as a new configuration version, or roll back to a previous version.

## Give users or teams access to an agent

Choose the users, teams or external systems allowed to use a deployed agent.

**When to use:**

- A user cannot see the agent in Workspace
- Only one department or team should use an agent
- An external system needs to call the agent with an API key

An agent without any permission can be used by everyone. Adding the first permission limits the agent to exactly the
people you add.

- [Grant access to an agent](grant-permission.md) — Allow users, teams or external systems (API keys) to use a deployed agent.

## Run a task for a worker agent

Give a worker agent a task with input data, then follow, restart or stop it.

**When to use:**

- User wants a worker agent to process a specific request right away
- User wants to restart or stop an agent task

Tasks can also start automatically on a [schedule](../schedule/create.md) or from a trigger.

- [Create a new task for a worker agent](create-task.md) — Run a worker agent once with input data entered manually in Control Room.

## Upgrade an agent to a new version

Update a deployed agent to the template's latest version after Studio publishes a new one.

**When to use:**

- The agent was just saved as a new version in Studio and the running agent needs that version
- The My Agents list shows a new-version badge

A deployed agent is not updated automatically when its template gets a new version; an IT Operator must upgrade it.

- [Upgrade an agent to the template's latest version](upgrade.md) — Move a deployed agent to the template's latest version after the agent is saved again in Studio.
