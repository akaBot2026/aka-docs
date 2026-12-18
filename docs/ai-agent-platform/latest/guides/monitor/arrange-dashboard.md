---
title: "Arrange and edit cards on the Dashboard"
description: "Change the order, title or size of cards, or remove cards from the Dashboard."
id: arrange-dashboard
sidebar_label: "Arrange and edit cards on the Dashboard"
sidebar_position: 9
displayed_sidebar: aiAgentPlatformSidebar
---

# Arrange and edit cards on the Dashboard

Change the order, title or size of cards, or remove cards from the Dashboard.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Dashboard**.

   ![Control Room Dashboard: bar chart, metric, pie chart and line chart cards; the View Mode switch](/static/img/ai-agent-platform/control-room/dashboard.webp)
2. To reorder, switch **View Mode** to **Drag Mode** and drag the cards.
3. To change a title or size, hover over the card and click the pencil icon. In the **Edit Card Settings** dialog, change the **Title**, **Column Span** and **Row Span** (1 to 3), then click **Save Changes**.

   ![Edit Card Settings dialog: Title, Column Span, Row Span; the Save Changes button is highlighted](/static/img/ai-agent-platform/control-room/dashboard-edit-card.webp)
4. To remove a card, hover over it and click the unpin icon. The card disappears immediately, without confirmation.
5. To export chart data, click **Export** and choose Excel, CSV, Word, TXT or image.

## Failure handling

- The Dashboard is empty: [pin a chart](pin-to-dashboard.md) from Statistics first.

## Prerequisite checks

- [The Dashboard has cards](../../troubleshooting/monitor/dashboard-has-cards.md) — At least one chart has been pinned to the Control Room Dashboard.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Build a monitoring dashboard in Control Room](overview.md) — Pin statistics charts to the Dashboard, arrange and resize them, and export the cards' data.
