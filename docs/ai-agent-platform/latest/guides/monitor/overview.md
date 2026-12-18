---
title: "Monitoring"
description: "Guides for Monitoring."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Monitoring

Guides for Monitoring.

## Monitor a work agent's tasks

See how many tasks a work agent has handled, which tasks failed or are running, and the details of each task.

**When to use:**

- User wants to know whether a work agent is running well
- User needs to see why an agent task failed

The agent dashboard is in Workspace, under the Agents group in the sidebar.

- [View a work agent's performance and tasks](view-agent-tasks.md) — Open a work agent's dashboard to see its status, performance charts and task lists.

## Look up audit logs

See which agent ran which task and when, along with the run's data.

**When to use:**

- You need to check when an agent ran a task
- You need a run's input data to investigate an incident

To see all of an agent's tasks, use that agent's task list in My Agents.

- [View audit logs](view-audit-logs.md) — Filter the audit log by entity type, date and hour, then view each record's details.

## Review a chat agent's conversations

Read back the conversations visitors had with a conversational agent, for example through a website chat widget, and see statistics.

**When to use:**

- User wants to know what visitors asked the agent
- User wants to see the agent's number of conversations and messages

The conversation list and charts are specific to the selected agent, and include conversations from anonymous visitors
through a website chat widget and from signed-in users.

- [View a chat agent's conversations](view-chat-conversations.md) — See statistics and read back every conversation of a conversational agent, from anonymous chat widget visitors and signed-in users.

## Build a monitoring dashboard in Control Room

Pin statistics charts to the Dashboard, arrange and resize them, and export the cards' data.

**When to use:**

- The operations team needs one screen that summarizes the agents' figures
- Chart data must be exported to Excel or an image for a report

Cards can only be added from the Statistics page; the Dashboard has no button to add cards.

- [Pin a chart to the Dashboard](pin-to-dashboard.md) — Pin a result card from Statistics so it appears on the Control Room Dashboard.
- [Arrange and edit cards on the Dashboard](arrange-dashboard.md) — Change the order, title or size of cards, or remove cards from the Dashboard.

## View an agent's statistics

Chart the figures an agent records, by choosing keys, asking a question in plain words or picking predefined metrics.

**When to use:**

- You need to know how much work an agent handled, or totals by day or month
- You need a chart to put on the shared dashboard

Raw Query chooses keys and a time range; Human Query takes a question in plain words; Metrics Query uses metrics
predefined for the deployed agent template version.

- [Chart an agent's figures over time](raw-statistics.md) — Choose an agent, figure keys and a time range to draw a chart in Raw Query mode.
- [Ask for figures in natural language](ask-statistics.md) — Ask a question in plain words in Human Query mode so the system builds the query and draws the chart.
- [View an agent's predefined metrics](metrics-statistics.md) — Choose a predefined metric for the agent in Metrics Query mode to see a chart right away.

## Rerun a failed task

Run a work agent's task again with the same input data.

**When to use:**

- A task failed because of a temporary error and needs to run again
- User wants to rerun a task after fixing the agent's configuration

Rerunning creates a new task; the old task stays in the history.

- [Rerun a task](rerun-task.md) — Create a new task from an old task's input data and run it right away.
