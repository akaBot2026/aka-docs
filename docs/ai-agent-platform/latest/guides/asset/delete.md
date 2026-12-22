---
title: "Delete an Asset"
description: "Delete an asset that is no longer used, after making sure no agent or workflow needs it."
id: delete
sidebar_label: "Delete an Asset"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Delete an Asset

Delete an asset that is no longer used, after making sure no agent or workflow needs it.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Asset** and click the trash icon on the asset's row.
2. Read the warning "Deleting this asset may affect running agents or workflows."

   ![Delete Asset confirmation dialog: warning about affected agents or workflows, name of the asset to delete; Cancel and Delete buttons](/static/img/ai-agent-platform/control-room/asset-delete-dialog.webp)

3. Click **Delete**. The message "Asset deleted successfully!" appears.

## Notes

- Deletion is permanent and cannot be undone, and the system does not check whether the asset is in use.

## Failure handling

- "Failed to delete asset": reload the page and try again.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Manage shared values for agents (Assets)](overview.md) — Create, edit or delete assets, which are values such as limits, emails or tokens that agents and workflows read when they run.
