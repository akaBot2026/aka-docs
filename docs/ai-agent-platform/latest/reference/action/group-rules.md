---
title: "Action group rules"
description: "Action group names must be unique and cannot be changed after creation; system-managed groups are read-only."
id: group-rules
sidebar_label: "Action group rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Action group rules

Action group names must be unique and cannot be changed after creation; system-managed groups are read-only.

**Requirement level:** Required

- **Group Name** and **Display Name** are required ("Group name is required", "Display name is required").
- Group names should contain only lowercase letters, digits and underscores (for example `my_native_group`).
- Duplicate group name: "ActionGroup with name … already exists in shared groups".
- "Group name cannot be changed when editing".
- System-managed groups have no buttons to update, delete, add or import actions.
- Deleting a group or an action cannot be undone.

## Used in these guides

- [Connect an MCP server](../../guides/action/connect-mcp.md) — Add an MCP server as an action group, test the connection and choose the tools (actions) for agents to use.
- [Create a Native action group](../../guides/action/create-native-group.md) — Create a group to hold self-defined Native actions.
