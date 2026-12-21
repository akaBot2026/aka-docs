---
title: "Chart an agent's figures over time"
description: "Choose an agent, figure keys and a time range to draw a chart in Raw Query mode."
id: raw-statistics
sidebar_label: "Chart an agent's figures over time"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Chart an agent's figures over time

Choose an agent, figure keys and a time range to draw a chart in Raw Query mode.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Statistics** and choose the **Raw Query** tab.

   ![Workflow Statistics page: the Raw Query, Human Query and Metrics Query tabs and the Select Agent field](/static/img/ai-agent-platform/control-room/statistics.webp)
2. Under **Select Agent**, choose the agent.
3. Under **Select Keys**, choose one or more keys the agent has recorded.
4. Under **Select Time Range**, keep the default of the last 30 days, or choose a **Commonly used** range such as Today, This Week, Last Month.
5. Under **Select Display Type**, choose the chart type and click **Execute**.

   ![Raw Query after running: Select Agent, Select Keys, Select Time Range, Select Display Type (Bar Chart); the agent figures card with a daily chart and an aggregation picker](/static/img/ai-agent-platform/control-room/statistics-raw.webp)
6. On the result card, change the aggregation level (Hour, Day, Month, Year) if needed.

## Failure handling

- "No keys available for this agent": the agent has not recorded any figures yet. Run the agent first.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [View an agent's statistics](overview.md) — Chart the figures an agent records, by choosing keys, asking a question in plain words or picking predefined metrics.
