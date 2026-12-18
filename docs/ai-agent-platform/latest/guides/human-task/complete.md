---
title: "Complete a human task"
description: "Open a pending task, read it, answer it the way the task type expects and submit it so the agent continues."
id: complete
sidebar_label: "Complete a human task"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Complete a human task

Open a pending task, read it, answer it the way the task type expects and submit it so the agent continues.

**Required permissions:** Business User

## Before you start

- **[Human task submission rules](../../reference/human-task/submit.md)**\
  Only pending tasks can be submitted, each task only once, and the response cannot be empty.

## Steps

1. In Workspace, open **Human Task**. By default the list filters **Status** to "Pending".
2. Optional: click the filter icon to open **Filter** and filter by **Status**, **Agent**, or **Sort by date**.
3. Click a task to see its details.

   ![Human Task page: task list on the left, task details on the right with the question and answer choices](/static/img/ai-agent-platform/work-room/human-task.webp)
4. Answer according to the task type:
   - Text input: type in "Enter response" and click **Submit**.
   - Choice: click a choice; the task is submitted immediately.
   - Form: fill in the form and submit it.
   - Person or group picker: make a selection and click **Submit**.
5. The system shows "Submitted Human Task!". The agent continues its work with your answer.

## Failure handling

- The input is locked: the task is no longer "Pending".
- You can also open a task from the agent page: **Agents** → the agent → **Need Attention** → click the task.

## Prerequisite checks

- [A human task is pending](../../troubleshooting/human-task/pending.md) — The human task has the status Pending, so it can still be filled in and submitted.

## Features used

- [Workspace](../access/features/work-room.md) — The Workspace application for chatting with agents, handling human tasks and following agents. For the Business User role.

