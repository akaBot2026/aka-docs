---
title: "Ask for figures in natural language"
description: "Ask a question in plain words in Human Query mode so the system builds the query and draws the chart."
id: ask-statistics
sidebar_label: "Ask for figures in natural language"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Ask for figures in natural language

Ask a question in plain words in Human Query mode so the system builds the query and draws the chart.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Statistics** and choose the **Human Query** tab.
2. Under **Select Agent**, choose the agent.
3. Under **Enter Question**, type a question, for example "Order count by month", and click **Search**.
4. Look at the resulting chart. Hover over the card and click the pin icon to [put the card on the Dashboard](pin-to-dashboard.md).

   ![Human Query: Select Agent, a question about invoices by month and the Search button; the resulting bar chart with the pin button highlighted](/static/img/ai-agent-platform/control-room/statistics-ask.webp)

## Failure handling

- "No result": rewrite the question more clearly (subject, time range), or choose one of the suggestions below.

## Prerequisite checks

- [The deployed agent is running](../../troubleshooting/deploy/agent-running.md) — The agent in My Agents has the status Running, so users can use it.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [View an agent's statistics](overview.md) — Chart the figures an agent records, by choosing keys, asking a question in plain words or picking predefined metrics.
- [Pin a chart to the Dashboard](pin-to-dashboard.md) — Pin a result card from Statistics so it appears on the Control Room Dashboard.
