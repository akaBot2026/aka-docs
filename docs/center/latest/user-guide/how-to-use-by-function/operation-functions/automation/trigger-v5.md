---
id: trigger-v5
title: "Trigger (v5.0.0.4+)"
sidebar_label: "Trigger (v5.0.0.4+)"
sidebar_position: 7
description: "User guide for akaBot Center Triggers in v5.0.0.4 and v5.0.0.5+, including multi-value conditions, active schedule search, Agent Pool alerts, and Trigger History."
displayed_sidebar: centerSidebar
---

# Trigger (v5.0.0.4+)

:::info Older Versions
Using akaBot Center **prior to v5.0.0.4**? See the [Trigger (Legacy)](./trigger.md) guide.
:::

**Triggers** let akaBot Center automatically react when something happens in your automation environment—for example, sending an email when a task fails, retrying a failed task, starting a task as soon as a new item enters a queue, or alerting your team when too many items are waiting in an Agent Pool.

akaBot Center supports three types of Triggers:

| Trigger Type | What It Watches | Common Examples |
| --- | --- | --- |
| **Task** | Changes in task status (`Running`, `Pending`, `Stopping`, `Failed`, `Successful`, `Stopped`) or tasks waiting/running too long | Email the team when a task fails, automatically retry a failed task, stop a stuck task, start a follow-up task, or call an external system |
| **Queue** | New items added to a specific Queue | Automatically start a task or process whenever a new item arrives in the queue |
| **Agent Pool** | Number of queue items reaching a threshold on one or more Agent Pools | Send an alert email when pending or failed items exceed a limit, without sending repeated alerts too often |

## What Changed by Version

| Version | Key Changes |
| --- | --- |
| **`v5.0.0.4`** | - **Multiple Values in One Condition (`Is one of`):** Select up to **2,000** values in a single condition (States, Agents, Agent Groups, Workflows, Sources, or Agent Pools) instead of creating duplicate triggers.<br />- **Cleaner Condition Summaries:** Readable summaries on the list view and expandable details (`+N Show more` / `Show less`) on the Trigger detail page. |
| **`v5.0.0.5`** | - **Active Schedule Filter and Live Search:** When choosing **Source = SCHEDULE**, the dropdown lists active schedules and lets you search directly by name. Older triggers referencing inactive schedules still display them cleanly when viewed or edited.<br />- **More Reliable Timeout Alerts:** Delayed or missed timeouts are automatically recovered, and triggers watching both **Pending** and **Running** track each state independently.<br />- **Smarter Email Delivery and Cooldown Protection:** Trigger emails are sent at a controlled pace (not all at once) and are sent again automatically if the mail server is temporarily busy. Agent Pool alerts respect **Alert Cooldown (Minutes)**, so you do not receive duplicate emails.<br />- **Safer Queue Triggers:** Each new queue item is handled by only one trigger run, so the same item never starts duplicate tasks.<br />- **Correct Behavior When Retries Is 0:** Setting **Maximum of retries** to `0` now performs zero retries (previously, `0` still retried up to 10 times). |

## Permissions

You must belong to an Organization Unit (OU) to view or manage triggers. Triggers and their history are always limited to your own Organization Unit.

| Action | Required Access |
| --- | --- |
| View trigger list, details, and history | Trigger — **View** |
| Create or clone a trigger | Trigger — **Create** |
| Edit a trigger | Trigger — **Edit** |
| Activate or deactivate a trigger | Schedule — **Edit** |
| Delete a trigger or history entries | Trigger — **Delete** |
| Browse and search Schedules in Trigger Source | Schedule — **View** |

## Managing Triggers

![Trigger List Overview](/static/img/center-trigger-list.png)

1. Open **Automation** **`(1)`** in the left navigation menu and select the **Triggers** tab **`(2)`**.
2. Use the **Search** box **`(3)`** to find triggers by name.
3. Click **`+ Create New`** **`(4)`** to create a new trigger.
4. On any row, use the **Action** icons **`(5)`**:
   - **View (eye icon):** Open the read-only detail page and **Trigger History**.
   - **More (`...`):** Choose **Edit**, **Clone** (create a new trigger pre-filled with the same settings), **Activated / Deactivated** (enable or pause the trigger), or **Delete**.
   - Select multiple checkboxes on the left to bulk-delete triggers.
5. Review the table columns **`(6)`**: **Name**, **Component** (`Task`, `Queue`, or `Agent Pool`), **Conditions**, **Activities**, **Status** (`Activated` / `Deactivated`), and **Created date**.

## Configuring Conditions

A Task trigger works in one of two ways:

- **Immediate trigger:** fires as soon as a task changes to one of the selected completed states (`Stopping`, `Failed`, `Successful`, `Stopped`).
- **Timeout trigger:** fires when a task stays in `Running` or `Pending` longer than the **Timeout (m)** you set.

Rules for conditions:

- Multiple condition rows are joined with **And** (`When` on the first row, `And` on each additional row) — **all** rows must match for the trigger to fire.
- Inside a single condition, selecting multiple values automatically changes the label from **Equal** to **Is one of** — matching **any** of the selected values is enough (up to **2,000** values per condition, available since **`v5.0.0.4`**).

### Task Triggers — Multi-Condition Builder

![Create Task Trigger Conditions](/static/img/center-trigger-create-conditions.png)

1. Enter a unique **Name** (`2` to `125` characters) and select **Component = Task** **`(1)`**.
2. On the first condition row **`(2)`**, choose **State** and select one or more states (for example, `Running` and `Pending`, shown as **Is one of `2 selected`**).
3. When selecting in-progress states (`Running` or `Pending`), enter **Timeout (m)** **`(3)`** in minutes (for example, `15` fires the trigger if a task remains in that state for 15 minutes).
   - When selecting completed states (`Stopping`, `Failed`, `Successful`, `Stopped`), you can instead set an optional daily time window (**From**, **To**, and **Time Zone**).
   - *Note:* You cannot mix in-progress states (`Running`, `Pending`) with completed states in the same trigger.
4. Click the red **`+`** button **`(4)`** to add more **And** conditions (such as **Workflow**, **Agent**, **Agent Group**, or **Source**), or click the trash icon to remove a row.

| Condition | How It Works | Rules and Notes |
| --- | --- | --- |
| **State** | Watch one or more task states (`Running`, `Pending`, `Stopping`, `Failed`, `Successful`, `Stopped`). | Cannot mix in-progress (`Running`, `Pending`) and completed states. |
| **Agent** | Match tasks running on one or more selected Agents. | Cannot be combined with **Agent Group**. |
| **Agent Group** | Match tasks belonging to one or more selected Agent Groups. | Cannot be combined with **Agent**. |
| **Workflow** | Match one or more selected Workflows. | If **Agent Group** is also used, every chosen Workflow must belong to one of those Agent Groups. |
| **Source** | Match tasks by how they were started: by a **SCHEDULE** (the task ran automatically on a schedule) or by another **TRIGGER** (the task was started by a different trigger). | Leave **Value** empty to match *any* schedule or *any* trigger. |

### Filtering Active Schedules in Source *(New in `v5.0.0.5`)*

![Trigger Source Schedule Search](/static/img/center-trigger-source-schedule.png)

1. Add a **Source** condition and set it to **`SCHEDULE`** **`(1)`**.
2. Open the **Value** dropdown and type in the **Search** box **`(2)`** to search active schedules by name.
3. Select one or more active schedules from the list **`(3)`** (or use **Check all** / **Clear all**).

:::tip Inactive or Deleted Items
If you open an existing trigger that references a schedule which is no longer active, that schedule still displays cleanly so you do not lose visibility. Deleted items appear as `#id (deleted)`.
:::

### Queue Triggers

- Set **Component = Queue**.
- Choose the **Queue** to watch (**When Queue Equal** a single queue). A Queue trigger watches **one** queue at a time and starts the configured **Start task** or **Start Process** action whenever a new item enters that queue.

### Agent Pool Triggers

![Create Agent Pool Trigger](/static/img/center-trigger-agent-pool.png)

1. Set **Component = Agent Pool** **`(1)`**.
2. Select one or more **Agent Pools** and choose which **Queue Status** values to count (`New`, `InProgress`, `Successful`, `Failed`) **`(2)`**. If you select multiple statuses, their counts are added together.
3. Set **Queue Item Threshold** (minimum items needed to fire, default `5`) and **Alert Cooldown (Minutes)** (minimum wait between consecutive alerts, default `10`) **`(3)`**.
4. Configure the **Send Mail** activity **`(4)`** by clicking **Notify**.

## Configuring Activities (Actions)

![Configure Trigger Activities](/static/img/center-trigger-activities.png)

You can add one or more activities (`Then` on the first row, `And` on additional rows). All configured activities run when the trigger fires:

1. **Send Mail** **`(1)`**: Click **Notify** to enter **Send To**, **Subject**, and **Body** (with dynamic placeholders below).
2. **Retry** **`(2)`**: Enter **Maximum of retries** (`0` to `10,000`). Since **`v5.0.0.5`**, setting `0` creates **no** retry tasks.
3. **Call API** **`(3)`**: Click **Config** to enter the **API** URL, **Method** (`GET`, `POST`, `PUT`, `DELETE`), **Headers**, **Retry Count**, and an optional **Data transformation script**.
4. **Start task** **`(4)`**: Choose **Agent** and **Workflow**, and use the red **`+`** button to add more activities.

### Complete List of Activities

| Activity | Task | Queue | Agent Pool | What You Configure |
| --- | :---: | :---: | :---: | --- |
| **Send Mail** | Yes | — | Yes | **Send To**, **Subject**, **Body** (via the **Notify** button). |
| **Start task** | Yes | Yes | — | **Agent** (required for Task; optional for Queue) and **Workflow** (required). |
| **Stop task** | Yes | — | — | Stops the task that triggered the event. |
| **Stop specific task** | Yes | — | — | **Agent**, **Workflow**, or both (at least one is required). |
| **Delete task** | Yes | — | — | Deletes the task that triggered the event. *(Hidden when State includes `Running`.)* |
| **Retry** | Yes | — | — | **Maximum of retries** (`0`–`10,000`; `0` disables retries). |
| **Schedule** | Yes | — | — | **Schedule** and action (**Enable** or **Disable**). |
| **Start Process** | Yes* | Yes* | — | Published **Process Name**. *(Shown only when Process Builder is enabled.)* |
| **Call API** | Yes | — | — | **API** URL, **Method**, **Headers**, **Retry Count**, optional **Data transformation script** (via **Config**). |

### Dynamic Email Placeholders

When writing a **Send Mail** subject or body, you can insert placeholders that are filled in automatically when the email is sent:

**For Task Triggers:**

| Placeholder | Replaced with |
| --- | --- |
| `${jobId}` | ID of the task |
| `${jobState}` | State of the task (for example `Failed`) |
| `${startTime}` / `${endTime}` | Time the task started / ended |
| `${workFlowId}` / `${workFlowName}` / `${workFlowVersion}` | ID, name, and version of the Workflow |
| `${agentId}` / `${agentName}` / `${agentGroupName}` | ID and name of the Agent, and name of its Agent Group |
| `${jobKey}`, `${errorAndOtherInfo}`, `${schedulesName}`, `${userName}` | Other task, schedule, and user details |

**For Agent Pool Triggers:**

| Placeholder | Replaced with |
| --- | --- |
| `${agentPoolName}` / `${agentPoolKey}` | Name and key of the Agent Pool |
| `${queueName}` | Name of the Queue |
| `${status}` / `${totalItem}` | Queue Status being counted, and the total number of items |

## Viewing Trigger Details and History

![Trigger Detail and History](/static/img/center-trigger-detail-history.png)

Click the **View (eye)** icon on any trigger to open its detail page:

1. **Header** **`(1)`**: Shows **Name**, **Component**, and the **Activated** switch.
2. **CONDITIONS** **`(2)`**: Displays all configured conditions. When many values are selected, click **`+N Show more`** / **`Show less`** to expand or collapse the full list.
3. **ACTIVITIES** **`(3)`**: Displays all configured actions, along with the **Back** button and **`...`** menu (**Edit**, **Clone**, **Activated / Deactivated**, **Delete**).
4. **Trigger History** **`(4)`**: Shows every past execution with **Created date**, **Status** (`Successful`, `Failed`, `Pending`, etc.), and **Automation** details. Select checkboxes to delete old history entries.

## Validation Rules

When saving a trigger, akaBot Center enforces these rules:

- **Unique Name:** Must be `2` to `125` characters and unique within your Organization Unit.
- **No Duplicate Conditions:** Each condition type (**State**, **Workflow**, **Agent**, **Agent Group**, **Source**) can be used at most once per trigger.
- **Agent vs. Agent Group:** You can use **Agent** or **Agent Group**, not both in the same trigger.
- **State Grouping:** You cannot mix in-progress states (`Running`, `Pending`) with completed states (`Stopping`, `Failed`, `Successful`, `Stopped`).
- **Time Window Order:** **From** time cannot be later than **To** time.
- **Workflow and Agent Group Match:** If both are selected, every chosen Workflow must belong to one of the selected Agent Groups.
- **Maximum Values:** Each multi-select condition supports up to **2,000** values.
- **Queue Limit:** A **Queue** trigger can listen to **1** queue only.
- **Stop Specific Task:** Requires at least an **Agent** or a **Workflow**.

## Frequently Asked Questions and Troubleshooting

### Why does a Schedule not appear in the Source dropdown?
Starting in **`v5.0.0.5`**, **Source = SCHEDULE** lists **active** schedules by default. Make sure the schedule is enabled, or type its name in the **Search** box inside the dropdown.

### Why did a Retry trigger not create a new task?
Check three things:
1. **Maximum of retries** is at least `1` (since **`v5.0.0.5`**, `0` means zero retries).
2. The target Agent is not already busy with another `Pending` or `Running` task.
3. The Agent and Workflow license is valid (otherwise the reason appears in **Trigger History**).

### Why did an Agent Pool alert email not arrive right away on a second spike?
Agent Pool triggers enforce **Alert Cooldown (Minutes)** and also prevent duplicate emails while a previous alert email is still being sent. Check **Trigger History** to see when the last alert was sent.

### Why did an immediate Task trigger show `Failed` with a `SKIPPED` message?
If the system was under heavy load and a task event was delayed by more than **30 minutes** (default), an *immediate* trigger (one that fires when a task changes state) is skipped on purpose, so an outdated action does not run unexpectedly. *Timeout* triggers (those that wait for a task to stay in a state too long) are never skipped by this check.

### Why did a Pending timeout trigger not fire for a holiday-postponed schedule?
If a Schedule's run falls on a holiday and the task is postponed to the next working day, the timeout check ignores that task until its new start time arrives. Tasks that are already being stopped are also ignored.

### What happens if the email server is temporarily unavailable?
Trigger emails are sent in the background with automatic retries and rate pacing. Temporary mail server issues are retried automatically without slowing down your tasks or workflows.
