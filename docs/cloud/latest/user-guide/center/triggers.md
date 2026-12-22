---
id: triggers
title: "Triggers"
sidebar_label: "Triggers"
sidebar_position: 6
description: "Create a trigger that starts an activity automatically when a condition is met."
displayed_sidebar: cloudSidebar
---

# Triggers

A trigger lets Center react automatically when something happens in your automation environment. A trigger has conditions (when it fires) and activities (what happens). For example, a trigger can send an email when a task fails or retry a failed task.

## Find a trigger

1. In **Automation**, click the **Triggers** tab ①.
2. In **Search** ②, type a trigger name.

   ![Triggers tab with search and Create New](/static/img/cloud/user-guide/3-6-triggers.webp)

The list shows the **Name**, **Component**, **Conditions**, **Activities**, **Status** and **Created date** of each trigger.

## Create a trigger

1. On the **Triggers** tab, click **Create New** ③.
2. In **Name** ①, type the trigger name.
3. In **Component** ②, select what the trigger watches, for example **Task**.
4. In **CONDITIONS**, click **+** ③ to add a condition that must be met.
5. In **ACTIVITIES**, click **+** ④ to add what happens when the conditions are met.
6. Optional: in **When no license is free** ⑤, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Maximum wait for a license (minutes)** | How long a task waits for a free license. If you leave it empty, the value is 1440 minutes (24 hours). |
   | **Fallback** | What the trigger does when the wait ends. The default is **Skip**. |

7. Click **Save** ⑥.

   ![Create a new Trigger dialog: name, component, conditions, activities and license wait](/static/img/cloud/user-guide/3-6-create-trigger.webp)

## Related topics

- [Tasks](./tasks.md)
- [Schedules and calendar](./schedules-and-calendar.md)
