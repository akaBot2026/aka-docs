---
title: "Chat widget rules"
description: "A chat widget needs a name and at least one conversational agent, runs only on allowed origins, and must be Enabled to work."
id: rules
sidebar_label: "Chat widget rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Chat widget rules

A chat widget needs a name and at least one conversational agent, runs only on allowed origins, and must be Enabled to work.

**Requirement level:** Required

- **Name** is required ("Name is required"); **Select Agent** needs at least one agent ("At least one agent must be selected").
- Choose only conversational agents. Work agents are not used for chat widgets.
- **Allowed Origins**: only websites whose origin is in the list can embed the chat widget. Use `*` for subdomains, for example
  `https://*.example.com`.
- A new chat widget is **Private** and not enabled by default; turn on **Enabled** to use it.
- **Public** lets you set limits: **Daily Max**, **Burst**, **Refill Rate** (whole numbers ≥ 0).
- The website must allow the chat widget's iframe to be embedded (Content Security Policy settings).

## Used in these guides

- [Create a chat widget](../../guides/chat-widget/create.md) — Create a chat widget linked to conversational agents, and set its allowed origins, visibility and appearance.
- [Embed a chat widget in a website](../../guides/chat-widget/embed.md) — Get the chat widget's embed code and paste it into the website's head section.
