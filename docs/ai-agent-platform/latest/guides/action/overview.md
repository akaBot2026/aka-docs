---
title: "Actions"
description: "Guides for Actions."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Actions

Guides for Actions.

## Add Native actions for agents

Create a Native action group and add self-defined actions or import them from a manifest.

**When to use:**

- User wants to add a self-written action for an agent or workflow
- User has an action manifest JSON file and wants to import it into the system

Native actions are organized in groups. Create the group first, then add actions to it.

- [Add actions to a Native group](add-native-action.md) — Add actions to a Native group, by entering them manually or importing them from a manifest JSON file.

## Connect an MCP server to give agents more tools

Add tools from an MCP server to Studio so agents and workflows can call them.

**When to use:**

- User has an MCP server and wants agents to use its tools
- An agent needs to call an external system over the MCP protocol

Each MCP server is added as an action group. The selected actions become tools for agents and workflows.

- [Connect an MCP server](connect-mcp.md) — Add an MCP server as an action group, test the connection and choose the tools (actions) for agents to use.

## Other tasks

- [Declare an action manually](create-native-action.md) — Create a new action in a Native group with the Add Action dialog.
- [Create a Native action group](create-native-group.md) — Create a group to hold self-defined Native actions.
- [Import actions from a manifest JSON](import-manifest.md) — Import actions into a Native group from a manifest JSON file.
