---
id: schedule-cloud
title: "Schedule (Center Cloud)"
sidebar_label: "Schedule (Center Cloud)"
sidebar_position: 6
description: "Create and manage schedules, Quartz Cron expressions (Advanced recurrence), and Holiday settings on akaBot Center Cloud."
displayed_sidebar: centerSidebar
---

# Schedule (Center Cloud)

**Schedule** in **akaBot Center Cloud** allows you to run workflows automatically at planned times or recurring intervals on assigned Agents. From the **Schedule** page, you can create, edit, enable, disable, or delete schedules, as well as configure organization-wide holidays under **Holiday settings**.

**Looking for Cron expressions?** Go to [Advanced Recurrence (Cron Expression)](#4-advanced-recurrence-cron-expression). **Using on-premises Center?** See [Differences from On-Premises](#5-differences-from-on-premises).

To open the Schedule page, go to **Automation > Schedule** in the left navigation menu. The page contains two sub-tabs:

- **Schedule**: View and manage all schedules.
- **Holiday settings**: Manage holidays used by schedules.

![Center Cloud Schedule listing page](/static/img/center-cloud-schedule-list.png)

## 1. Schedule Listing Overview

The **Schedule** table lists all configured schedules along with the **+ Create New** button and filter controls (**Search**, **Choose agent**, **Choose workflow**).

| Column | Description |
| --- | --- |
| **Checkbox** | Select one or more schedules for bulk **Delete**. Selecting the header checkbox selects all schedules on the current page. |
| **Action** | Quick actions for each schedule: click the **View** (eye) icon to view details, or click **`...`** to open the action menu (**Edit**, **Clone**, **Start Now**, **Disabled**, **Delete**). |
| **Name** | Name of the schedule (sortable). |
| **Agent Group** | The Agent Group associated with the workflow. |
| **Workflow** | The workflow executed by the schedule. |
| **Version** | Package version published to akaBot Center Cloud that will be executed. |
| **Status** | Current status of the schedule (`Scheduled`, `Disabled`, `Complete`, etc.). |
| **Start Time** | Configured start date/time of the schedule. |
| **End Time** | Configured end date/time of the schedule, if set. |
| **Next Run Time** | Next scheduled execution timestamp. |
| **Last Run Time** | Most recent execution timestamp. |
| **Trigger Details** | Human-readable summary of the recurrence rule. |
| **Created By** | User who created the schedule. |

### Search and Filter Schedules

| Filter | Description |
| --- | --- |
| **Search** | Search schedules by keyword (schedule name). |
| **Choose agent** | Filter schedules assigned to a specific Agent. |
| **Choose workflow** | Filter schedules linked to a specific Workflow. |

---

## 2. Create or Edit a Schedule

Click **+ Create New** on the Schedule listing page to open the **Create a new schedule** dialog.

### General Information

| Field | Required | Description |
| --- | --- | --- |
| **Name** | Yes | Unique name for the schedule. |
| **Workflow** | Yes | Select the workflow to execute from the **Choose workflow** dropdown. |
| **Time Zone** | Yes | Select the IANA time zone used to evaluate the schedule (for example, `(UTC+7:00) Asia/Bangkok`). |

After completing the general fields, configure the four tabs below and click **Save** (or **Cancel** to discard changes).

### Tab 1: Trigger

Select a **Recurrence** option to define when the schedule runs. For recurring modes, Center Cloud displays a **"When will the sessions start?"** preview showing the next two scheduled timestamps in the selected **Time Zone**.

![Center Cloud Create a new schedule - Trigger tab](/static/img/center-cloud-schedule-create-trigger.png)

| Recurrence | Fields | Description |
| --- | --- | --- |
| **Once** | `Start Date*`, `At` (`HH:mm`) | Runs the workflow a single time on the specified date and time. |
| **Minutes** | `Start Date*`, `End Date`, `Every [N] minute(s)` | Runs repeatedly every *N* minutes between the start and end dates. |
| **Hourly** | `Start Date*`, `End Date`, `Every [N] Hours` | Runs repeatedly every *N* hours between the start and end dates. |
| **Daily** | `Start Date*`, `End Date`, `At` (`HH:mm`) | Runs once per day at the specified hour and minute. |
| **Weekly** | `Start Date*`, `End Date`, `Every day at` (`HH:mm`), Weekday checkboxes (`Monday`–`Sunday`) | Runs at the specified time on the selected days of the week. |
| **Monthly** | `Start Date*`, `End Date`, `At` (`HH:mm`), `On` (`Day` or `The` ordinal + weekday), Month checkboxes (`January`–`December`) | Runs on specific calendar days or relative weekdays in the selected months. |
| **Advanced** | `Start Date*`, `End Date`, `Cron Expression*` | Runs according to a Quartz Cron expression. See [Advanced Recurrence (Cron Expression)](#4-advanced-recurrence-cron-expression) below. |

### Tab 2: ExecutionTarget

Select the individual Agents that will run the scheduled workflow (`Name`, `Machine name`, `Status`):

![Center Cloud Create a new schedule - ExecutionTarget tab](/static/img/center-cloud-schedule-create-execution-target.png)

### Tab 3: Parameters

Define or override workflow input parameters for this schedule by clicking **Add** and specifying **Parameter Name**, **Type**, and **Value**:

![Center Cloud Create a new schedule - Parameters tab](/static/img/center-cloud-schedule-create-parameters.png)

### Tab 4: Holiday settings

Configure how this schedule behaves when a scheduled run falls on a configured holiday:

![Center Cloud Create a new schedule - Holiday settings tab](/static/img/center-cloud-schedule-create-holiday-settings.png)

- **When executing a scheduled task on Holiday, Agents will:**
  - **Continue with the scheduled task** *(default)*: Executes normally even if the date is marked as a holiday.
  - **Skip the task on holiday**: Skips execution on configured holidays. Use **Also skip** to select additional days of the week to skip.
  - **Delay the task until the next workday**: Postpones the run until the next working day. Use **Also Delay** to select additional days of the week to delay.
    - **At (hh:mm)**: The time at which a delayed run starts. For example, if the schedule is set to run at 07:00 and **At** is set to 09:00, a run that is delayed because of a holiday starts at 09:00.

---

## 3. Holiday Settings

Holidays are managed centrally under **Automation > Schedule > Holiday settings**, and then applied per schedule via the **Holiday settings** tab in the schedule dialog.

![Center Cloud Holiday settings listing page](/static/img/center-cloud-schedule-holiday-settings-list.png)

- Filter configured holidays by **Year**.
- Table columns: `Checkbox`, `Action`, `Date`, `Day`, `Name`.

### Create a Holiday

1. Go to **Automation > Schedule > Holiday settings** and click **+ Create New**.
2. In the **Create a holiday** dialog, fill in:
   - **Holiday name\***: Display name for the holiday (for example, `New Year's Day`).
   - **From date\***: Date or date range of the holiday.
3. Click **Save**.

![Center Cloud Create a holiday dialog](/static/img/center-cloud-schedule-holiday-create.png)

---

## 4. Advanced Recurrence (Cron Expression)

When **Recurrence** is set to **Advanced**, you define a custom recurring schedule with a **Cron Expression**, together with **Start Date** (`DD/MM/YYYY`), optional **End Date**, **Time Zone**, and **Holiday settings**.

For example, `0 0 9 ? * MON-FRI` runs the workflow at 09:00:00 every Monday to Friday, in the selected **Time Zone**.

![Center Cloud Create a new schedule with Advanced Recurrence](/static/img/center-cloud-schedule-advanced-cron.png)

### 4.1. Cron Expression Format

akaBot Center Cloud uses **Quartz Scheduler (`CronTrigger`)** on the backend. A valid Cron expression has **6 mandatory fields** and **1 optional field (`Year`)**, separated by single spaces:

```text
<Seconds> <Minutes> <Hours> <Day of Month> <Month> <Day of Week> [Year]
```

:::important Use 6 or 7 fields. Do not use 5-field Unix cron.
- `Seconds` is the **1st field** and is **mandatory**. For schedules that run at a specific minute, set it to `0` (for example, `0 0 9 ? * MON-FRI`).
- **Do not enter 5-field Unix cron expressions** (such as `0 9 * * 1-5`). The preview (*"When will the sessions start?"*) accepts them by assuming `Seconds = 0`, but Center Cloud submits your input **verbatim** to the backend without adding `Seconds`, so a 5-field expression can fail on the Quartz backend.
:::

| Position | Field | Required | Allowed Values | Allowed Special Characters |
| --- | --- | --- | --- | --- |
| 1 | **Seconds** | **Yes** | `0–59` | `, - * /` |
| 2 | **Minutes** | **Yes** | `0–59` | `, - * /` |
| 3 | **Hours** | **Yes** | `0–23` (24-hour format) | `, - * /` |
| 4 | **Day of Month** | **Yes** | `1–31` | `, - * ? / L W` |
| 5 | **Month** | **Yes** | `1–12` or `JAN–DEC` | `, - * /` |
| 6 | **Day of Week** | **Yes** | `SUN–SAT` *(recommended)* or `1–7` (`1 = SUN`, `7 = SAT`) | `, - * ? / L #` |
| 7 | **Year** | No | `1970–2099` | `, - * /` |

### 4.2. Step-by-Step: Create a Schedule with a Cron Expression

This example runs a workflow at 09:00 on weekdays and handles holidays.

1. *(Optional)* Add your organization's holidays under **Automation > Schedule > Holiday settings > + Create New**.
2. Go to **Automation > Schedule > + Create New**.
3. Enter **Name**, select **Workflow** (**Choose workflow**), and select the target **Time Zone** (for example, `(UTC+7:00) Asia/Bangkok`).
4. On the **Trigger** tab:
   - Set **Recurrence** to **Advanced**.
   - Set **Start Date** (and optional **End Date**).
   - Enter `0 0 9 ? * MON-FRI` in **Cron Expression**.
   - Confirm the next two timestamps under **When will the sessions start?**.
5. On the **ExecutionTarget** tab, select the target Agent(s).6. On the **Holiday settings** tab, select **Skip the task on holiday** (or **Delay the task until the next workday** if the batch must still run after a holiday).
7. Click **Save**.

### 4.3. Common Cron Expression Examples

All examples use **6-field Quartz syntax** (`Seconds` included) and are evaluated in the schedule's **Time Zone**.

| Use Case | Cron Expression | Recommended Holiday Setting | Expected Behavior |
| --- | --- | --- | --- |
| Every 15 minutes (24/7 monitoring) | `0 0/15 * * * ?` | **Continue with the scheduled task** | Runs at `:00`, `:15`, `:30`, `:45` every hour, including holidays. |
| Every 30 seconds | `0/30 * * * * ?` | **Continue with the scheduled task** | Runs at `:00` and `:30` of every minute (demonstrates the `Seconds` field). |
| Every hour during business hours (08:00–17:00), Mon–Fri | `0 0 8-17 ? * MON-FRI` | **Skip the task on holiday** | Runs hourly 08:00–17:00 on weekdays; skipped on configured holidays. |
| Daily at 09:00 on business days (Mon–Fri) | `0 0 9 ? * MON-FRI` | **Skip the task on holiday** | Runs at 09:00:00 Mon–Fri; skips configured holidays. |
| Daily at 08:30 (every day, postpone on holiday) | `0 30 8 * * ?` | **Delay the task until the next workday** | Runs daily at 08:30:00; if a date is a holiday, postpones to the next working day. |
| Twice daily at 09:00 and 14:30, Mon–Fri | Create two schedules: `0 0 9 ? * MON-FRI` and `0 30 14 ? * MON-FRI` | **Skip the task on holiday** | Runs strictly at `09:00:00` and `14:30:00` on business days (combining `0 0,30 9,14 ? * MON-FRI` would fire 4 times: 09:00, 09:30, 14:00, 14:30). |
| Weekly on Monday at 07:00 | `0 0 7 ? * MON` | **Delay the task until the next workday** | Runs every Monday at 07:00:00; if Monday is a holiday, runs on the next workday. |
| Monthly on the 1st at 06:00 | `0 0 6 1 * ?` | **Delay the task until the next workday** | Runs on the 1st of every month at 06:00:00; if the 1st is a holiday, runs on the next workday. |
| Month-end closing (last day of every month at 18:00) | `0 0 18 L * ?` | **Delay the task until the next workday** | Automatically adjusts for 28/29/30/31-day months (`L`); postpones if the last day is a holiday. |
| First Monday of every month at 09:00 | `0 0 9 ? * MON#1` | **Delay the task until the next workday** | Runs on the 1st Monday of each month at 09:00:00; uses 3-letter `MON#1` so preview and Quartz match. |
| Quarterly (Jan, Apr, Jul, Oct 1st at 00:00) | `0 0 0 1 1,4,7,10 ?` | **Continue with the scheduled task** | Runs at midnight on the first day of each quarter. |

### 4.4. Rules for Reliable Configuration

Before saving an **Advanced** schedule, check the **"When will the sessions start?"** preview below the **Cron Expression** box.

:::warning Rules to follow
1. **Use `?` in either Day of Month or Day of Week:** Put `?` in whichever field you are not using (for example, `0 0 9 15 * ?` for the 15th of every month, or `0 0 9 ? * MON-FRI` for weekdays).
2. **Use 3-letter weekday names (`SUN`–`SAT`) instead of numbers:** Quartz numbers weekdays as `1 = SUN ... 7 = SAT`, whereas the UI preview uses Unix numbering (`0` / `7 = SUN`, `1 = MON ... 6 = SAT`). For example, `0 0 9 ? * 2#1` previews as the 1st **Tuesday** in the UI instead of Monday, while `0 0 9 ? * MON#1` evaluates as the 1st **Monday** in both the UI preview and the backend scheduler.
3. **Verify the preview before clicking Save:** Confirm that *"The first session will start at ..."* and *"The second session will start at ..."* match your expected run times in the chosen **Time Zone**.
:::

:::note Limitations of the Center Cloud input box
- **`W` is not accepted.** Entering `W` (for example, `0 0 9 15W * ?`) triggers the validation error `Invalid characters, got value: 15W`.
- **The `Year` field is ignored by the preview.** Specifying a future year (such as `0 0 9 ? * MON-FRI 2027`) still previews dates in the current year. Use **Start Date** and **End Date** to bound the active date range instead.
:::

### 4.5. Special Characters Reference

| Character | Meaning | Applicable Fields | Example |
| --- | --- | --- | --- |
| `*` | Every value ("all") | All fields | `0 * * * * ?` (every minute) |
| `?` | No specific value (required in either **Day of Month** or **Day of Week** when the other is specified) | Day of Month, Day of Week | `0 0 9 ? * MON-FRI` |
| `-` | Inclusive range of values | All fields | `MON-FRI`, `9-17` |
| `,` | List of specific values | All fields | `MON,WED,FRI`, `0,30` |
| `/` | Increment (step) starting from a value (`start/step`) | All numeric fields | `0 0/15 * * * ?` (every 15 minutes starting at `:00`) |
| `L` | Last day of the month, or last specified weekday of the month (`<day>L`) | Day of Month, Day of Week | `0 0 18 L * ?` (18:00 on the last day of every month) |
| `#` | Nth occurrence of a weekday in the month (`<day>#<N>`) | Day of Week | `0 0 9 ? * MON#1` (09:00 on the 1st Monday of every month) |
| `W` | Nearest weekday (Mon–Fri) to the given day of month | Day of Month *(not accepted by the Center Cloud input box — see the limitations in section 4.4)* | `0 0 9 15W * ?` |

---

## 5. Differences from On-Premises

Compared with on-premises akaBot Center (see [Schedule](./schedule.md)), Center Cloud has these Schedule differences:

- **ExecutionTarget** lists individual **Agents** only. There is no **Agent Pool** target type. To run a workflow on an Agent Pool on Center Cloud, see [Agent Pool](../../../agent-pool.md).
- Holiday management is under the **Holiday settings** tab. It supports **Holiday** entries only. **Make-up Workday** and bulk calendar Import/Export are not available on Center Cloud.
- Invalid Cron tokens display detailed parser messages directly below the input box.
