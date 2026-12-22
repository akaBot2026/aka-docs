---
title: "Connect an MCP server"
description: "Add an MCP server as an action group, test the connection and choose the tools (actions) for agents to use."
id: connect-mcp
sidebar_label: "Connect an MCP server"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Connect an MCP server

Add an MCP server as an action group, test the connection and choose the tools (actions) for agents to use.

**Required permissions:** Developer

## Before you start

- **[Action group rules](../../reference/action/group-rules.md)**\
  Action group names must be unique and cannot be changed after creation; system-managed groups are read-only.

## Steps

1. In Studio, open **Actions → MCP** and click **Add MCP Server**.

   ![Actions → MCP page: MCP group cards; the Add MCP Server button is highlighted](/static/img/ai-agent-platform/studio/action-mcp.webp)
2. Enter the **Group Name**.

   ![Add MCP Server dialog: Group Name, Server URL Source, MCP Server, Authentication Type, Connect button](/static/img/ai-agent-platform/studio/mcp-dialog.webp)
3. Under **Server URL Source**, choose **Available MCP Servers** and pick an **MCP Server**, or choose **Enter URL Manually** and enter the **Server URL** (for example `https://api.example.com/mcp`).
4. Choose the **Authentication Type**: **No Authentication**, **API Key** (enter the **Header Name** and **Header Value**), **Credential** or **Credential Connection**. If you picked an available MCP server, the authentication type is set automatically and cannot be changed.
5. Click **Connect** to load the server's action list.
6. All actions are selected by default. Unselect the actions you do not need (or click **Unselect All**), then click **Add \{n\} Actions**. The system shows "MCP group added successfully!".

## Failure handling

- "Failed to connect to MCP server": check the URL and the authentication type, then click **Connect** again.
- To test the connection of a group you added: open the group for editing and click **Test**.
- To reload the tool list later: open the group for editing and click **Reload**.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

