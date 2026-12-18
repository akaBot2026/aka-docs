---
title: "View an agent's predefined metrics"
description: "Choose a predefined metric for the agent in Metrics Query mode to see a chart right away."
id: metrics-statistics
sidebar_label: "View an agent's predefined metrics"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# View an agent's predefined metrics

Choose a predefined metric for the agent in Metrics Query mode to see a chart right away.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Statistics** and choose the **Metrics Query** tab.
2. Under **Select Agent**, choose the agent.
3. Under **Select Metrics**, choose a metric. The resulting chart appears right away.

   ![Metrics Query: Select Agent, Select Metrics set to invoices by status; the resulting pie chart, the pin button highlighted and the Export button](/static/img/ai-agent-platform/control-room/statistics-metrics.webp)
4. Hover over the card and click the pin icon to put the card on the **Dashboard**.

## Failure handling

- "No metrics": the deployed agent template version has no metrics. Use Human Query.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [View an agent's statistics](overview.md) — Chart the figures an agent records, by choosing keys, asking a question in plain words or picking predefined metrics.
- [Pin a chart to the Dashboard](pin-to-dashboard.md) — Pin a result card from Statistics so it appears on the Control Room Dashboard.
