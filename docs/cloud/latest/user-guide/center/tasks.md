---
id: tasks
title: "Tasks"
sidebar_label: "Tasks"
sidebar_position: 3
description: "Find tasks, understand task states, and run a workflow now on one or more machines."
displayed_sidebar: cloudSidebar
---

# Tasks

A task is one run of a workflow on a machine. A task can be created manually on the **Task** tab, started automatically by a schedule, or started in attended mode from the Akabot Agent app. The **Task** tab shows all of them, whichever way they were started.

## Find tasks

1. In the menu on the left, click **Automation**. The **Task** tab opens ①.
2. Select **In Progress**, **Scheduled** or **Historical** ② to choose which tasks the list shows.
3. Use the filters ③ to narrow the list. Type a name in **Search**, or select a machine, a workflow or a state.

   ![Task tab: tabs of the Automation page, task views, filters and Create New](/static/img/cloud/user-guide/3-3-tasks.webp)

In the list, the **State** column shows the current state of each task:

| State | Meaning |
| --- | --- |
| **Pending** | The task has not run yet. |
| **Running** | The task is running. |
| **Successful** | The task has completed successfully. |
| **Stopped** | The task has been stopped. |
| **Failed** | The task encountered an error and stopped. |

The **Source** column shows how the task was started:

| Source | Meaning |
| --- | --- |
| **Manual** | Someone created the task in Center, for example with **Create New**. |
| **Agent** | The task was started in attended mode from the Akabot Agent app. |
| **Schedule** | A schedule started the task. |

## Run a workflow now

:::important
The workflow must exist before you create the task. See [Workflows](./workflows.md).
:::

1. On the **Task** tab, click **Create New** ④.
2. In **Workflow** ①, select the workflow.
3. On the **Machine** tab ②, select the machines ④ that run the task. The list shows the machines that can run the selected workflow.
4. Optional: on the **Parameters** tab ③, type the input values.
5. Click **Save** ⑤.

   ![Create a new Task dialog: workflow, Machine and Parameters tabs, machine list and Save](/static/img/cloud/user-guide/3-3-create-task.webp)

Center deploys the task to the selected machines and the task runs immediately. The **Task** tab shows the state of each task in real time.

## Related topics

- [Workflows](./workflows.md)
- [Schedules and calendar](./schedules-and-calendar.md)
- [Logs](./logs.md)
