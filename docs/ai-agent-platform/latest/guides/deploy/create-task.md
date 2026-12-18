---
title: "Create a new task for a worker agent"
description: "Run a worker agent once with input data entered manually in Control Room."
id: create-task
sidebar_label: "Create a new task for a worker agent"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a new task for a worker agent

Run a worker agent once with input data entered manually in Control Room.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **My Agents**, click **View** on the agent's row and open the **Task List** tab.

   ![Task List tab of a deployed agent: table of tasks with status and time; the New Task button is highlighted](/static/img/ai-agent-platform/control-room/my-agent-tasks.webp)
2. Click **New Task**.
3. In the **Create new task** dialog, fill in the **Input Data** as parameter pairs:
   - Each row has a **Key** and a value. Click the icon to the right of the Key field to choose the value type (String, Number, Boolean, Object, Array).
   - Click **Add Parameter** to add a row; click the trash icon to remove a row.
   - If the agent or workflow declares input parameters, those rows are prefilled; you only enter the values.
4. Click **Create Task**. The task starts right away and the task detail page opens.
5. On the detail page, follow the steps that have run. You can **Restart Task** or **Stop Task**.

   ![Task detail page: task name and status, the workflow steps that ran on the canvas, Restart button](/static/img/ai-agent-platform/control-room/task-detail.webp)

## Failure handling

- Object or Array values must be valid JSON.
- "Failed to create task": check the input parameters and try again.
- "You don't have permission to access this agent": you need [access to the agent](../../troubleshooting/deploy/agent-accessible.md).

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

