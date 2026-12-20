---
id: schedules-and-calendar
title: "Schedules and calendar"
sidebar_label: "Schedules and calendar"
sidebar_position: 5
description: "Create schedules that run workflows automatically and set holidays and make-up workdays in the calendar."
displayed_sidebar: cloudSidebar
---

# Schedules and calendar

A schedule runs a workflow automatically at a planned time or at recurring intervals on the machines you choose. In **Calendar Setting**, you define the holidays and make-up workdays that schedules use.

## Before you start

- The workflow that the schedule runs must exist. See [Workflows](./workflows.md).

## Find schedules

1. In **Automation**, click the **Schedule** tab ①.
2. Select **Schedule** or **Calendar Setting** ② to switch between the list of schedules and the calendar.
3. Use the filters ③ to find a schedule. Type a name in **Search**, or select a machine, a workflow or a status.
4. To download the list, click **Export** ④.

   ![Schedule tab: Schedule and Calendar Setting views, filters, Export and Create New](/static/img/cloud/user-guide/3-5-schedules.webp)

The **Status** column shows the state of each schedule:

| Status | Meaning |
| --- | --- |
| **Scheduled** | The schedule is active and waits for the next run. |
| **Disabled** | The schedule is paused. |
| **Complete** | The schedule has finished running. |

## Create a schedule

1. On the **Schedule** tab, click **Create New** ⑤ (see the screenshot above).
2. Enter the following information:

   | Field | Required | Description |
   | --- | --- | --- |
   | **Name** ① | Yes | The schedule name, for example **Daily invoice run**. |
   | **Workflow** ② | Yes | The workflow that the schedule runs. |
   | **Time Zone** ③ | Yes | The time zone in which Center evaluates the schedule. Check that it is correct. |

3. Click the **Trigger** tab ④.
4. In **Recurrence** ⑤, select how often the schedule runs, for example **Minutes**, **Daily** or **Weekly**. The fields below the list change with your choice. For **Minutes**, set the interval in **Every** (minutes).
5. In **Start Date** and, if needed, **End Date** ⑥, select the period in which the schedule is active.
6. Check the preview ⑦. It shows the start times of the first and second sessions in the selected time zone.

   ![Create a new schedule dialog, Trigger tab: name, workflow, time zone, recurrence, dates and preview](/static/img/cloud/user-guide/3-5-create-schedule-trigger.webp)

7. Click the **Execution Target** tab ①.
8. In **Target Type** ②, select **Machine Group** or another type.
9. In the list ③, select the machines that run the workflow.
10. Optional: in **Maximum wait for a license** ④, type the number of minutes a task waits when no license is free. If you leave it empty, the value is 1440 minutes (24 hours).

    ![Create a new schedule dialog, Execution Target tab: target type, machines and license wait](/static/img/cloud/user-guide/3-5-create-schedule-target.webp)

11. Click **Save** at the bottom right of the dialog. **Save** is available on every tab of the dialog.

:::note
The dialog has two more tabs. Use **Parameters** to set input values for the workflow. Use **Calendar Setting** to define how this schedule behaves on special days.
:::

## Add holidays and make-up workdays

1. On the **Schedule** tab, click **Calendar Setting** ①.
2. Select the **Year** ② and, if needed, the **Day type** ③ to filter the list of special days.
3. Click **Create New** ④. To see more actions, click **⋯** ⑤.

   ![Calendar Setting view: year and day type filters, Create New and more actions](/static/img/cloud/user-guide/3-5-calendar.webp)

4. In **Name** ①, type a name, for example **New Year holiday**.
5. In **Date** ②, select the start date and the end date.
6. In **Day type** ③, select one of the following:
   - **Holiday**: scheduled tasks do not run on this day.
   - **Make-up Workday**: scheduled tasks run on this day, even if it is normally a non-working day.
7. Click **Save** ④.

   ![Create a special day dialog: name, date range, day type and Save](/static/img/cloud/user-guide/3-5-special-day.webp)

## Related topics

- [Workflows](./workflows.md)
- [Tasks](./tasks.md)
