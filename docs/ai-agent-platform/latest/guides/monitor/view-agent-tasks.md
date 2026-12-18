---
title: "View a work agent's performance and tasks"
description: "Open a work agent's dashboard to see its status, performance charts and task lists."
id: view-agent-tasks
sidebar_label: "View a work agent's performance and tasks"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# View a work agent's performance and tasks

Open a work agent's dashboard to see its status, performance charts and task lists.

**Required permissions:** Business User

## Steps

1. In Workspace, under the **Agents** group in the sidebar, click the agent. The colored dot shows its status: green is running, yellow is waiting, gray is stopped, red is failed.
2. On the **Dashboard** tab, see the agent's details and the **Task Performance**, **Human Task Performance** and **Work items** charts for the last 7 days.

   ![Work agent dashboard: agent details, Task Performance and Human Task Performance charts; Need Attention, Failed, In Progress and Processed tabs on the left](/static/img/ai-agent-platform/work-room/agent-dashboard.webp)
3. Open the **Failed**, **In Progress** or **Processed** tab to see the task list.
4. Click a task to see its details: status, times, **Input Data** and the progress of each step.

   ![Task details dialog in Workspace: task name, ID, Status Error, Created At, Ended At, Input Data section; the Rerun Task button is highlighted](/static/img/ai-agent-platform/work-room/task-detail.webp)

## Prerequisite checks

- [The user has access to the agent](../../troubleshooting/deploy/agent-accessible.md) — The user is allowed to use the agent, because the agent has no access limits or the user (or their team) is in the Permissions tab.

## Features used

- [Workspace](../access/features/work-room.md) — The Workspace application for chatting with agents, handling human tasks and following agents. For the Business User role.

## Used in these guides

- [Rerun a task](rerun-task.md) — Create a new task from an old task's input data and run it right away.
