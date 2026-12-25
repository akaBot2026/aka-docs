---
title: "Create a schedule to run an agent"
description: "Make an agent run once at a set time or repeat on a cycle."
id: create
sidebar_label: "Create a schedule to run an agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a schedule to run an agent

Make an agent run once at a set time or repeat on a cycle.

**Required permissions:** IT Operator

## Before you start

- **[Schedule rules](../../reference/schedule/rules.md)**\
  A schedule needs a name, an agent, a time zone, and a start time (once) or an interval/Cron expression (recurring).

## Steps

1. In Control Room, open **Schedules** and click **Create Schedule**.

   ![Schedules page: table of Name, Agent, Status, Frequency, run times; the Create Schedule button is highlighted](/static/img/ai-agent-platform/control-room/schedules.webp)
2. Enter the **Name**, choose the **Agent** and the **Time Zone**.
3. Choose the **Frequency Type**: **Once** (enter the **Start Time**, optionally the **End Time**) or **Recurring** (choose the **Interval Unit** and **Interval Value**, or enter a **Cron Expression** with the ADVANCED unit).
4. Optional: enter **Input Parameters**, turn on **Enable retry on failure**, add **Tags**.
5. Click **Create**.

## Failure handling

- To stop it temporarily: choose **Pause** on the schedule's row; choose **Resume** to run it again.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

