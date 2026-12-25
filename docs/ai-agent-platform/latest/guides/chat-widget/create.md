---
title: "Create a chat widget"
description: "Create a chat widget linked to conversational agents, and set its allowed origins, visibility and appearance."
id: create
sidebar_label: "Create a chat widget"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a chat widget

Create a chat widget linked to conversational agents, and set its allowed origins, visibility and appearance.

**Required permissions:** IT Operator

## Before you start

- **[Chat widget rules](../../reference/chat-widget/rules.md)**\
  A chat widget needs a name and at least one conversational agent, runs only on allowed origins, and must be Enabled to work.

## Steps

1. In Control Room, open **Chat Widget** and click **Create Chat Widget**.

   ![Chat Widgets list page: table of Name, Description, Agents, Type, Enabled; the Create Chat Widget button is highlighted](/static/img/ai-agent-platform/control-room/chat-widgets.webp)
2. Enter the **Name** and **Description**.

   ![Create chat widget form, Create Chat Widget tab: Name, Description, Select Agent, Allowed Origins, Visibility (Public or Private), Enabled; Customize Appearance tab](/static/img/ai-agent-platform/control-room/chat-widget-form.webp)
3. Under **Select Agent**, choose one or more deployed conversational agents.
4. Enter the **Allowed Origins**, for example `https://example.com`.
5. Choose the **Visibility**: **Private** or **Public** (enter limits if needed), and turn on **Enabled**.
6. Optional: open the **Customize Appearance** tab to change colors and fonts.
7. Click **Create Chat Widget**. The system shows "Chat widget created successfully!".

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Embed a chat widget in a website](embed.md) — Get the chat widget's embed code and paste it into the website's head section.
