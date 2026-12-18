---
title: "Embed a chat widget in a website"
description: "Get the chat widget's embed code and paste it into the website's head section."
id: embed
sidebar_label: "Embed a chat widget in a website"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Embed a chat widget in a website

Get the chat widget's embed code and paste it into the website's head section.

**Required permissions:** IT Operator

## Before you start

- **[Chat widget rules](../../reference/chat-widget/rules.md)**\
  A chat widget needs a name and at least one conversational agent, runs only on allowed origins, and must be Enabled to work.

## Steps

1. In Control Room, open **Chat Widget** and open the chat widget for editing.
2. On the general settings tab, click **Copy embedded code**.

   ![Chat widget edit form: Select Agent, Allowed Origins, Visibility, limits, Enabled; the Copy embedded code button is highlighted, next to Cancel and Update](/static/img/ai-agent-platform/control-room/chat-widget-embed.webp)
3. Paste the script tag into the `<head>` section of the website's HTML.
4. Allow the website to embed the chat widget's iframe (Content Security Policy).
5. Reload the website to see the chat widget.

## Failure handling

- The chat widget does not appear: check that **Enabled** is on and the website's origin is in **Allowed Origins**.

## Preparation guides

- [Create a chat widget](create.md) — Create a chat widget linked to conversational agents, and set its allowed origins, visibility and appearance.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

