---
title: "Create an Asset"
description: "Store a shared value (string, number, true/false, secret, JSON) for agents and workflows to read when they run."
id: create
sidebar_label: "Create an Asset"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create an Asset

Store a shared value (string, number, true/false, secret, JSON) for agents and workflows to read when they run.

**Required permissions:** IT Operator

## Before you start

- **[Asset rules](../../reference/asset/rules.md)**\
  Assets created in the UI always have global scope; the name and type cannot be changed after creation.

## Steps

1. In Control Room, open **Asset** and click **Create Asset**.

   ![Assets page: table of Name, Description, Value (Secret values hidden), Tags, Type; Scope and Type filters; the Create Asset button is highlighted](/static/img/ai-agent-platform/control-room/asset.webp)
2. In the **Create New Asset** dialog, enter the **Name** and **Description**, and choose **Tags** if needed.

   ![Create New Asset dialog: Name, Description, Tags, Type (String), Value; Cancel and Create buttons](/static/img/ai-agent-platform/control-room/asset-dialog.webp)
3. Choose the **Type** and enter the **Value**.
4. Click **Create**. The message "Asset saved successfully" appears.

## Failure handling

- "Failed to save asset": click **Retry**. Check that the name does not match another asset.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Manage shared values for agents (Assets)](overview.md) — Create, edit or delete assets, which are values such as limits, emails or tokens that agents and workflows read when they run.
