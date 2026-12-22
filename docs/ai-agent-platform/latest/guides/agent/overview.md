---
title: "Agents"
description: "Guides for Agents."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Agents

Guides for Agents.

## Create and publish an agent

Build a new AI agent in Studio and save a version so it becomes a deployable agent template.

**When to use:**

- User wants to create a new AI agent for the business
- User wants to change an agent's runbook or model and publish a new version

Agents are built in Studio. Each save creates a new version, publishes the agent and updates its agent template; IT
Operators use this template to [deploy the agent](../deploy/from-template.md) in Control Room.

- [Design and save an agent version](design-and-save.md) — Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template.

## Test an agent before deployment

Run the agent in Studio to see whether it answers and works correctly.

**When to use:**

- User has just changed the runbook and wants to see how the agent behaves
- The agent answers incorrectly and the user wants to see each step to find the problem

Testing runs the agent in Studio's test environment, without affecting deployed agents.

- [Test an agent](test.md) — Run the agent directly in Studio and see the result in the Debug tab before deployment.

## Other tasks

- [Create a new agent](create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.
