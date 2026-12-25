---
title: "Workspace"
description: "The Workspace application for chatting with agents, handling human tasks and following agents. For the Business User role."
id: work-room
sidebar_label: "Workspace"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Workspace

The Workspace application for chatting with agents, handling human tasks and following agents. For the Business User role.

**Required permissions:** Business User

Workspace (path `/work-room`; the app switcher at the top of the page shows "Workspace"; the home page shows
"Work Room") has **Chat Channel**, **Human Task** and two agent groups in the sidebar: **Agents** (worker agents)
and **Chat Agents** (conversational agents).

The pages require the **Business User** role (`akb-business-user`). Users only see the agents they have been
granted access to.

## Screens

- ![Task list in Workspace: table of Task Name, Status, Type, Input Data, Created Date, Started At](/static/img/ai-agent-platform/work-room/agent-request.webp)

## Used in these guides

- [Rename or delete chat history](../../chat/manage-history.md) — Reopen, rename or delete a past conversation with an agent.
- [Chat with an agent](../../chat/talk-to-agent.md) — Choose a conversational agent in Chat Channel and send a message; the conversation is saved to the history.
- [Complete a human task](../../human-task/complete.md) — Open a pending task, read it, answer it the way the task type expects and submit it so the agent continues.
- [Wait for an agent to create a new human task](../../human-task/wait-for-new.md) — Human tasks are created by an agent or workflow when it needs input from a person; users cannot create them in Workspace.
- [Rerun a task](../../monitor/rerun-task.md) — Create a new task from an old task's input data and run it right away.
- [View a work agent's performance and tasks](../../monitor/view-agent-tasks.md) — Open a work agent's dashboard to see its status, performance charts and task lists.
- [View a chat agent's conversations](../../monitor/view-chat-conversations.md) — See statistics and read back every conversation of a conversational agent, from anonymous chat widget visitors and signed-in users.
