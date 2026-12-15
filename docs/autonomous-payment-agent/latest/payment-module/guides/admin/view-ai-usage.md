---
title: "AI token usage"
description: "Administrators can view AI token usage by day and user for document processing and the assistant."
id: view-ai-usage
sidebar_label: AI token usage
sidebar_position: 10
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI token usage

Administrators can view AI token usage by day and user for document processing and the assistant.

**When to use:**

- AI costs are increasing, and administrators want to know who is using the most tokens.
- Administrators want to view the daily token total for document processing or the assistant.

Each tab in AI Settings has its own Usage section. The data may take about 5 minutes to update.

## Steps

1. In the sidebar, under **Administration**, open **AI Settings** (administrators only, on desktop); select the **Document Processing** tab (invoice reading, document splitting, reconciliation) or the **Assistant** tab (chat panel).

2. Scroll to the bottom of the tab and open the **Usage** section (2) (the heading already shows the total tokens for the date range).

   ![Expanded Usage section: (2) heading with total tokens, (3) date range field, (4) Total tokens next to Input, Output, Model calls, Active users; Tokens per day chart and Users table with Share](/static/img/view-ai-usage.webp)

3. Select a date range in the date field (3) at the top of the section (defaults to the last 30 days; dates use the organization’s time zone).

4. View **Total tokens** (4), **Input**, **Output**, **Model calls**, **Active users**, the tokens-per-day chart, and the **Users** table with **Share**; click the arrow on a row to view that user’s daily usage.

## Troubleshooting

- Recent usage is not shown yet: new usage appears after about five minutes. The **Other** row groups usage that could not be associated with an Autonomous Payment Agent - Payment module user.
- Date ranges longer than 366 days are rejected: select a shorter range.
