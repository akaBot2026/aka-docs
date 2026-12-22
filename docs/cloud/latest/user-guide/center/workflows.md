---
id: workflows
title: "Workflows"
sidebar_label: "Workflows"
sidebar_position: 4
description: "Create a workflow that links a package version to a machine group, and find existing workflows."
displayed_sidebar: cloudSidebar
---

# Workflows

A workflow links a package version to a machine group. When you link a package to a machine group, Center distributes the package to all machines in that group. You can then run the workflow from the **Task** tab or from a schedule.

## Before you start

- Upload or publish the package you want to use. See [Packages](./packages.md).
- Create the machine group that runs the workflow. See [Machine groups](./machine-groups.md). You can also create a group while you create the workflow.

## Find a workflow

1. In **Automation**, click the **Workflow** tab ①.
2. Use the filters ② to find a workflow. Type a name in **Search**, or select a machine group or a package.

   ![Workflow tab with filters and Create New](/static/img/cloud/user-guide/3-4-workflows.webp)

## Create a workflow

1. On the **Workflow** tab, click **Create New** ③.
2. On the **General** tab, enter the following information:

   | Field | Required | Description |
   | --- | --- | --- |
   | **Package name** ② | Yes | The package to deploy. |
   | **Package Version** ③ | Yes | The version of the package you selected. |
   | **Machine Group** ④ | Yes | The machine group that runs the workflow. To create a new group, click **+** next to the list. |
   | **Task priority** ⑤ | Yes | The priority of the tasks of this workflow. The default is **Medium**. |
   | **Description** | No | A description of the workflow. |

3. In **Retention Policy** ⑥, enter the following information:

   | Field | Required | Description |
   | --- | --- | --- |
   | **Retention period** | Yes | The number of days that Center keeps the data of the tasks before it deletes them. Enter a value from 7 to 180. The default is 30. |
   | **Apply to task states** | Yes | The task states that the cleanup applies to. |

4. Optional: use the **Parameters** and **Machine Environment** tabs ① to add input parameters and machine environment variables to the workflow.
5. Click **Save** ⑦.

   ![Create a new Workflow dialog: General tab with package, version, machine group, task priority and retention policy](/static/img/cloud/user-guide/3-4-create-workflow.webp)

## Related topics

- [Tasks](./tasks.md)
- [Schedules and calendar](./schedules-and-calendar.md)
