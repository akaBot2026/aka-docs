---
id: schedule
title: "Schedule"
sidebar_label: "Schedule"
sidebar_position: 3
description: "Create and manage schedules, Quartz Cron expressions (Advanced recurrence), and Calendar Settings (Holidays and Make-up Workdays) in akaBot Center."
displayed_sidebar: centerSidebar
---

# Schedule

:::note Using akaBot Center Cloud?
This page describes **on-premises** akaBot Center. For Center Cloud, see [Schedule (Center Cloud)](./schedule-cloud.md). Center Cloud differs in the Execution Target (individual Agents only, no Agent Pool) and in Holiday handling (no Make-up Workday).
:::

**Schedule** allows you to run workflows automatically at planned times or recurring intervals on assigned Agents or Agent Pools. From the **Schedule** page, you can create, edit, clone, enable, disable, export, or delete schedules, as well as configure organization-wide **Holidays** and **Make-up Workdays** under **Calendar Setting**.

To open the Schedule page, go to **Automation > Schedule** in the left navigation menu. The page contains two sub-tabs:

- **Schedule**: View and manage all schedules.
- **Calendar Setting**: Manage Holidays and Make-up Workdays used by schedules.

![Schedule listing page](/static/img/center-schedule-list.png)

## 1. Schedule Listing Overview

The **Schedule** table displays all configured schedules with pagination (`Page Size`: `10`, `15`, `20`, `25`, `50`, `100`) and top-level actions (**Export**, **+ Create New**, and **Delete** when one or more rows are selected).

| Column | Description |
| --- | --- |
| **Checkbox** | Select one or more schedules for bulk **Delete**. Selecting the header checkbox selects all schedules on the current page. |
| **Action** | Quick actions for each schedule: click the **View** (eye) icon to open the Schedule Details page, or click **`...`** to open the action menu (**Edit**, **Clone**, **Enable / Disable**, **Delete**). |
| **Name** | Name of the schedule (sortable). |
| **Agent Group** | The Agent Group associated with the workflow (clickable link). |
| **Workflow** | The workflow executed by the schedule (clickable link). |
| **Version** | Package version published to akaBot Center that will be executed. |
| **Status** | Current status of the schedule: `Scheduled` (active and waiting for the next run), `Disabled` (paused), `Complete` (finished executing), or `None`. |
| **Start Time** | Configured start date/time of the schedule (sortable). |
| **End Time** | Configured end date/time of the schedule, if set (sortable). |
| **Next Run Time** | Next scheduled execution timestamp. |
| **Last Run Time** | Most recent execution timestamp. |
| **Trigger Details** | Human-readable summary of the recurrence rule (for example, `Every hour`, `Every 15 minutes`). |
| **Created By** | User who created the schedule. |

### Search and Filter Schedules

Use the filter bar above the table to narrow down the schedule list:

| Filter | Description |
| --- | --- |
| **Search** | Search schedules by keyword (schedule name). |
| **Select Agent...** | Filter schedules assigned to a specific Agent. |
| **Select Workflow...** | Filter schedules linked to a specific Workflow. |
| **Select Status...** | Filter by schedule status: `Disabled`, `Scheduled`, `None`, or `Complete`. |

---

## 2. View Schedule Details

Click the **View** (eye) icon in the **Action** column to open the **Schedule Details** page (`Schedule / <Schedule Name>`).

![Schedule Details page](/static/img/center-schedule-details.png)

The Details page is organized into two cards:

1. **Schedule Configuration (top card)**:
   - **Schedule**: Displays general information (`Agent Group`, `Workflow`, `Version`, `Forward To`, `Status`, `Name`, `Start Time`, `Created By`, `Next Run Time`, `End Time`, `Trigger Details`, `Last Run Time`) along with **Back** and **`...`** (**Edit**, **Clone**, **Enable / Disable**, **Delete**) actions.
   - **Parameters**: Lists the input parameters (`Parameter Name`, `Type`, `Value`) configured for the schedule.
   - **Calendar Setting**: Shows the schedule's holiday policy and whether **Run on make-up workdays** is enabled.
2. **Execution History & Targets (bottom card)**:
   - **Agent**: Lists assigned Agents (`Name`, `Version`, `Status`, `Agent Group`, `Machine name`, `Machine Username`, `Description`, `Created By`).
   - **Task in progress**: Displays tasks currently running from this schedule.
   - **Task done**: Displays completed tasks with filters (`Select time range`, `Search`, `Select Agent...`, `Select State...`) and task details (`Agent`, `State`, `Start Time`, `End Time`, `Source`, `Command`, `Task Id`, `Created Date`, `Created By`).

---

## 3. Create or Edit a Schedule

Click **+ Create New** on the Schedule listing page (or open **`...` > Edit** / **Clone** on an existing schedule) to open the **Create a new schedule** dialog.

### General Information

| Field | Required | Description |
| --- | --- | --- |
| **Name** | Yes | Unique name for the schedule. |
| **Workflow** | Yes | Select the workflow to execute from the dropdown (`Select Workflow...`). |
| **Time Zone** | Yes | Select the IANA time zone used to evaluate the schedule (for example, `(UTC+7:00) Asia/Bangkok`). |

After completing the general fields, configure the four tabs below and click **Save** (or **Cancel** to discard changes).

### Tab 1: Trigger

Select a **Recurrence** type to define when the schedule runs. For all recurring modes except **Once**, akaBot Center displays a **"When will the sessions start?"** preview showing the next two scheduled timestamps in the selected **Time Zone**.

![Create a new schedule - Trigger tab](/static/img/center-schedule-create-trigger.png)

| Recurrence | Fields | Description |
| --- | --- | --- |
| **Once** | `Start Date*`, `At` (`HH:mm`) | Runs the workflow a single time on the specified date and time. |
| **Minutes** | `Start Date*`, `End Date`, `Every [N] minute(s)` | Runs repeatedly every *N* minutes between the start and end dates. |
| **Hourly** | `Start Date*`, `End Date`, `Every [N] Hours` | Runs repeatedly every *N* hours between the start and end dates. |
| **Daily** | `Start Date*`, `End Date`, `At` (`HH:mm`) | Runs once per day at the specified hour and minute. |
| **Weekly** | `Start Date*`, `End Date`, `Every day at` (`HH:mm`), Weekday checkboxes (`Monday`–`Sunday`) | Runs at the specified time on the selected days of the week. |
| **Monthly** | `Start Date*`, `End Date`, `At` (`HH:mm`), `On` (`Day` multi-select `1–31` or `The` ordinal + weekday, e.g., `1st Sunday`), Month checkboxes (`January`–`December`) | Runs on specific calendar days or relative weekdays in the selected months. |
| **Advanced** | `Start Date*`, `End Date`, `Cron Expression*` | Runs according to a Quartz Cron expression. See [Advanced Recurrence (Cron Expression Specification)](#6-advanced-recurrence-cron-expression-specification) below. |

### Tab 2: Execution Target

Choose where the scheduled workflow runs:

![Create a new schedule - Execution Target tab](/static/img/center-schedule-create-execution-target.png)

- **Target Type\***: Choose **Agent Group** (select one or more specific Agents from the table) or **Agent Pool** (dispatch runs to an Agent Pool; available on supported on-premises Center versions).
- **Search**: Filter available targets by name.
- **Target Table**: Select targets using the checkboxes (`Name`, `Machine name`, `Status`).

### Tab 3: Parameters

Define or override workflow input parameters for this schedule:

![Create a new schedule - Parameters tab](/static/img/center-schedule-create-parameters.png)

- Click **Add** to add input parameters (when supported by the selected workflow) and specify **Parameter Name**, **Type**, and **Value**.

### Tab 4: Calendar Setting

Configure how this schedule interacts with Holidays and Make-up Workdays defined in [Calendar Setting](#5-calendar-setting-holiday--make-up-workday):

![Create a new schedule - Calendar Setting tab](/static/img/center-schedule-create-calendar-setting.png)

- **When a task is scheduled on a holiday:**
  - **Run on the holiday as scheduled** *(default)*: Executes normally even if the date is marked as a Holiday.
  - **Do not run on the holiday**: Skips execution on configured Holidays.
  - **Run on the next workday instead**: Postpones the run to the next working day (skipping consecutive holidays/non-working days).
- **Run on make-up workdays** *(checkbox, default unchecked)*:
  - *"Runs at the configured trigger time even if outside the regular schedule."*
  - For example, if a schedule runs Monday–Friday at `09:00:00` and a Saturday is configured as a **Make-up Workday**, enabling this option triggers the schedule at `09:00:00` on that Saturday as well.

---

## 4. Manage Schedules (Edit, Clone, Enable/Disable, Delete)

Click the **`...`** button in the **Action** column of any schedule row (or on the Schedule Details page) to access management actions:

![Schedule row action menu](/static/img/center-schedule-action-menu.png)

- **Edit**: Open the schedule dialog to modify its configuration.
- **Clone**: Open a pre-filled schedule dialog to create a copy with a new name.
- **Enable / Disable**: Toggle whether the schedule is active (`Scheduled`) or paused (`Disabled`).
- **Delete**: Opens a confirmation dialog (*"Are you sure you want to delete `<Schedule Name>`?"*) with an optional **Delete related items?** checkbox. Click **Delete** to confirm or **Cancel** to abort.
- **Bulk Delete**: Select multiple rows using the checkboxes in the first column, then click the **Delete** button that appears next to **Export** at the top right.
- **Export**: Click **Export** at the top right of the Schedule listing page to export schedule data.

---

## 5. Calendar Setting (Holiday & Make-up Workday)

Calendar rules are managed centrally under **Automation > Schedule > Calendar Setting**, and then referenced by individual schedules on their **Calendar Setting** tab.

![Calendar Setting listing page](/static/img/center-schedule-calendar-setting-list.png)

### Manage Special Days

- **Filter**: Filter entries by **Search**, **Year**, and **Day type** (`All types`, `Holiday`, `Make-up Workday`).
- **Import / Export**: Click the **`...`** button next to **+ Create New** to **Export** or **Import** calendar entries in bulk.
- **Table Columns**: `Checkbox`, `Action`, `Date`, `Day`, `Day type`, `Name`.

### Create a Special Day

1. Go to **Automation > Schedule > Calendar Setting** and click **+ Create New**.
2. In the **Create a special day** dialog, fill in:
   - **Name\***: Display name for the special day (for example, `New Year's Day` or `Tet Make-up Day`).
   - **Date\***: Date range (`Start date` to `End date`).
   - **Day type\***:
     - **Holiday** *(default)*: *"Scheduled tasks won't run on this day."*
     - **Make-up Workday**: *"Scheduled tasks will run on this day, even if it would normally be a non-working day."*
3. Click **Save**.

![Create a special day dialog](/static/img/center-schedule-calendar-create-special-day.png)

---

## 6. Advanced Recurrence (Cron Expression Specification)

When **Recurrence** is set to **Advanced**, akaBot Center lets you define custom recurring schedules using a **Cron Expression** together with **Start Date**, optional **End Date**, **Time Zone**, and **Calendar Setting**.

![Create a new schedule with Advanced Recurrence](/static/img/center-schedule-advanced-cron.png)

### 6.1. Official Cron Specification

akaBot Center uses **Quartz Scheduler (`CronTrigger`)** on the backend. A valid Cron expression consists of **6 mandatory fields** and **1 optional field (`Year`)**, separated by single spaces:

```text
<Seconds> <Minutes> <Hours> <Day of Month> <Month> <Day of Week> [Year]
```

| Position | Field | Required | Allowed Values | Allowed Special Characters |
| --- | --- | --- | --- | --- |
| 1 | **Seconds** | **Yes** | `0–59` | `, - * /` |
| 2 | **Minutes** | **Yes** | `0–59` | `, - * /` |
| 3 | **Hours** | **Yes** | `0–23` (24-hour format) | `, - * /` |
| 4 | **Day of Month** | **Yes** | `1–31` | `, - * ? / L W` |
| 5 | **Month** | **Yes** | `1–12` or `JAN–DEC` | `, - * /` |
| 6 | **Day of Week** | **Yes** | `SUN–SAT` *(recommended)* or `1–7` (`1 = SUN`, `7 = SAT`) | `, - * ? / L #` |
| 7 | **Year** | No | `1970–2099` | `, - * /` |

:::important Seconds Field Is Required (Use 6 or 7 Fields — Do Not Use 5-Field Unix Cron)
- **Does akaBot Center support and require the `Seconds` field?** **Yes.** `Seconds` is the **1st field** and is **mandatory** for the Quartz scheduler backend. For standard minute-based schedules, set the first field to `0` (for example, `0 0 9 ? * MON-FRI`).
- **Do not enter 5-field Unix cron expressions** (such as `0 9 * * 1-5`). Even though the UI preview (*"When will the sessions start?"*) accepts 5-field expressions locally by assuming `Seconds = 0`, akaBot Center sends your input **verbatim** to the backend without prepending `Seconds`. Using a 5-field expression can fail on the backend and prevents *Make-up Workday* preview calculation.
- **Recommended format:** Always use a **6-field Quartz expression** (or 7-field if you need to restrict the `Year`).
:::

### 6.2. Special Characters Reference

| Character | Meaning | Applicable Fields | Example |
| --- | --- | --- | --- |
| `*` | Every value ("all") | All fields | `0 * * * * ?` (every minute) |
| `?` | No specific value (required in either **Day of Month** or **Day of Week** when the other is specified) | Day of Month, Day of Week | `0 0 9 ? * MON-FRI` |
| `-` | Inclusive range of values | All fields | `MON-FRI`, `9-17` |
| `,` | List of specific values | All fields | `MON,WED,FRI`, `0,30` |
| `/` | Increment (step) starting from a value (`start/step`) | All numeric fields | `0 0/15 * * * ?` (every 15 minutes starting at `:00`) |
| `L` | Last day of the month, or last specified weekday of the month (`<day>L`) | Day of Month, Day of Week | `0 0 18 L * ?` (18:00 on the last day of every month) |
| `#` | Nth occurrence of a weekday in the month (`<day>#<N>`) | Day of Week | `0 0 9 ? * MON#1` (09:00 on the 1st Monday of every month) |
| `W` | Nearest weekday (Mon–Fri) to the given day of month | Day of Month *(Quartz backend only — see note below)* | `0 0 9 15W * ?` |

### 6.3. Rules & UI Preview Caveats

Before saving an **Advanced** schedule, check the **"When will the sessions start?"** preview shown directly below the **Cron Expression** box (it displays the next two run timestamps in the selected **Time Zone**):

:::warning Important Rules for Reliable Configuration
1. **Use `?` in either Day of Month or Day of Week:** In Quartz, you cannot specify concrete values (or `*` in strict Quartz mode) in both **Day of Month** and **Day of Week** at the same time. Put `?` in whichever field you are not using (for example, `0 0 9 15 * ?` for the 15th of every month, or `0 0 9 ? * MON-FRI` for weekdays).
2. **Always use 3-letter weekday names (`SUN`–`SAT`) instead of numbers:** Quartz numbers weekdays as `1 = SUN ... 7 = SAT`, whereas the client-side UI preview uses Unix numbering (`0` / `7 = SUN`, `1 = MON ... 6 = SAT`). Using `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN` guarantees that the UI preview and the backend scheduler evaluate the exact same day.
3. **Avoid `W` if you rely on UI preview validation:** The client-side preview does not support `W` (for example, `0 0 9 15W * ?`) and will display `Invalid Input. The given trigger will never fire!`.
4. **7th field (`Year`) is ignored by the UI preview:** If you specify a future year (such as `0 0 9 ? * MON-FRI 2027`), the UI preview ignores the `Year` field and still shows upcoming dates in the current year. Use **Start Date** and **End Date** to bound the active date range instead.
5. **Verify the preview before clicking Save:** The **Save** button is enabled as soon as the **Cron Expression** box is non-empty. Always confirm that *"The first session will start at ..."* and *"The second session will start at ..."* match your expected run times.
:::

### 6.4. Common Cron Expression Examples (with Calendar / Holiday Settings)

All examples below use **6-field Quartz syntax** (`Seconds` included) and are evaluated in the schedule's configured **Time Zone**.

| Use Case | Cron Expression | Recommended Calendar Setting | Expected Behavior |
| --- | --- | --- | --- |
| Every 15 minutes (24/7 monitoring) | `0 0/15 * * * ?` | **Run on the holiday as scheduled** | Runs at `:00`, `:15`, `:30`, `:45` every hour, including holidays. |
| Every 30 seconds | `0/30 * * * * ?` | **Run on the holiday as scheduled** | Runs at `:00` and `:30` of every minute (demonstrates the `Seconds` field). |
| Every hour during business hours (08:00–17:00), Mon–Fri | `0 0 8-17 ? * MON-FRI` | **Do not run on the holiday** + check **Run on make-up workdays** | Runs hourly 08:00–17:00 on working weekdays; skipped on holidays; also runs on configured make-up workdays. |
| Daily at 09:00 on business days (Mon–Fri) | `0 0 9 ? * MON-FRI` | **Do not run on the holiday** + check **Run on make-up workdays** | Runs at 09:00:00 Mon–Fri; skips holidays; runs at 09:00:00 on make-up workdays (e.g., a make-up Saturday). |
| Daily at 08:30 (every day, postpone on holiday) | `0 30 8 * * ?` | **Run on the next workday instead** | Runs daily at 08:30:00; if a date is a Holiday, postpones to the next working day. |
| Twice daily at 09:00 and 14:30, Mon–Fri | `0 0,30 9,14 ? * MON-FRI` *(or two separate schedules if minutes differ)* | **Do not run on the holiday** | Note: `0 0,30 9,14 ? * MON-FRI` runs at 09:00, 09:30, 14:00, and 14:30. For exact `09:00` and `14:30` only, create two schedules (`0 0 9 ? * MON-FRI` and `0 30 14 ? * MON-FRI`). |
| Weekly on Monday at 07:00 | `0 0 7 ? * MON` | **Run on the next workday instead** | Runs every Monday at 07:00:00; if Monday is a Holiday, runs on Tuesday (next workday). |
| Monthly on the 1st at 06:00 | `0 0 6 1 * ?` | **Run on the next workday instead** | Runs on the 1st of every month at 06:00:00; if the 1st is a Holiday (e.g., Jan 1), runs on the next workday. |
| Month-end closing (last day of every month at 18:00) | `0 0 18 L * ?` | **Run on the next workday instead** | Automatically adjusts for 28/29/30/31-day months (`L`); postpones if the last day is a Holiday. |
| First Monday of every month at 09:00 | `0 0 9 ? * MON#1` | **Run on the next workday instead** | Runs on the 1st Monday of each month at 09:00:00; uses 3-letter `MON#1` so preview and Quartz match. |
| Quarterly (Jan, Apr, Jul, Oct 1st at 00:00) | `0 0 0 1 1,4,7,10 ?` | **Run on the holiday as scheduled** | Runs at midnight on the first day of each quarter. |

:::tip Step-by-Step Quick Setup Example (Weekday Batch + Holiday Handling)
1. First, add your organization's holidays and make-up workdays under **Automation > Schedule > Calendar Setting > + Create New**.
2. Go to **Automation > Schedule > + Create New**.
3. Enter **Name**, select **Workflow**, and select the target **Time Zone** (for example, `(UTC+7:00) Asia/Bangkok`).
4. On the **Trigger** tab:
   - Set **Recurrence** to **Advanced**.
   - Set **Start Date** (and optional **End Date**).
   - Enter `0 0 9 ? * MON-FRI` in **Cron Expression**.
   - Confirm the next two timestamps under **When will the sessions start?** (for example, `09:00:00` on the next two weekdays).
5. On the **Execution Target** tab, select the target Agent(s) or Agent Pool.
6. On the **Calendar Setting** tab:
   - Select **Do not run on the holiday** (or **Run on the next workday instead** if the batch must still execute after a holiday).
   - Check **Run on make-up workdays** if the batch should also run on designated make-up Saturdays/Sundays.
7. Click **Save**.
:::
