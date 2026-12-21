---
title: "Edit an Asset value"
description: "Change the description, tags or value of an existing asset."
id: edit
sidebar_label: "Edit an Asset value"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Edit an Asset value

Change the description, tags or value of an existing asset.

**Required permissions:** IT Operator

## Before you start

- **[Asset rules](../../reference/asset/rules.md)**\
  Assets created in the UI always have global scope; the name and type cannot be changed after creation.

## Steps

1. In Control Room, open **Asset**. Find the asset with the **Search** box, the **Type:** filter or tags.
2. Click the asset name or the pencil icon.
3. In the **Edit Asset** dialog, change the **Description**, **Tags** or **Value**. **Name** and **Type** are locked and cannot be edited.

   ![Edit Asset dialog: Name and Type locked; Description, Tags and Value editable; Cancel and Save buttons](/static/img/ai-agent-platform/control-room/asset-edit-dialog.webp)
4. Click **Save**. The message "Asset updated successfully" appears.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Manage shared values for agents (Assets)](overview.md) — Create, edit or delete assets, which are values such as limits, emails or tokens that agents and workflows read when they run.
