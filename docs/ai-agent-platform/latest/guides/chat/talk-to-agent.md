---
title: "Chat with an agent"
description: "Choose a conversational agent in Chat Channel and send a message; the conversation is saved to the history."
id: talk-to-agent
sidebar_label: "Chat with an agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Chat with an agent

Choose a conversational agent in Chat Channel and send a message; the conversation is saved to the history.

**Required permissions:** Business User

## Steps

1. In Workspace, open **Chat Channel**. The page shows "Select A Agent To Start Chat".

   ![Chat Channel page in Workspace: heading asking to select an agent and a Search chats box; the sidebar has Agents and Chat Agents groups](/static/img/ai-agent-platform/work-room/chat-channel.webp)
2. Find the agent with the search box if needed, then click the agent's card.
3. Read the greeting and choose a quick suggestion, or type your own question.

   ![Chat window with a customer service assistant: conversation history on the left, greeting and quick suggestions, message box at the bottom](/static/img/ai-agent-platform/work-room/chat.webp)
4. Send the message and read the answer. The conversation appears in the history list on the left.

## Failure handling

- "No agents available": no running conversational agent you are allowed to use exists yet. Ask the IT Operator to
  [deploy one](../deploy/from-template.md) or [grant access](../deploy/grant-permission.md).
- "Error loading agents": try again later.

## Good to know

- **[Chat attachment limits](../../reference/chat/attachments.md)**\
  Attachments can be sent only when the agent has Attachments turned on, within that agent's limits on file count, size and type.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.
- [The user has access to the agent](../../troubleshooting/deploy/agent-accessible.md) — The user is allowed to use the agent, because the agent has no access limits or the user (or their team) is in the Permissions tab.

## Features used

- [Workspace](../access/features/work-room.md) — The Workspace application for chatting with agents, handling human tasks and following agents. For the Business User role.

