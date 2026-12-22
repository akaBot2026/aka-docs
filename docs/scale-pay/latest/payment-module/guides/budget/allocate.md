---
title: "Budget allocation"
description: "Budget managers want to set limits by period, category, and entity (and project when project-based allocation is enabled)."
id: allocate
sidebar_label: Budget allocation
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Budget allocation

Budget managers want to set limits by period, category, and entity (and project when project-based allocation is enabled).

**When to use:**

- At the start of a period, you need to set budgets for categories.
- Budget managers want to allocate amounts for a period.

Limits are the basis for the request's Remaining amount and Budget Check.

## Before you start

- **[Allocation import rules](overview.md#allocation-import-rules)** — Amounts must be non-negative; each combination can appear only once per batch; a batch can contain up to 5000 rows; notes can contain up to 1024 characters.

## Steps

1. In the sidebar, under **Budget Management**, open **Budget Allocation** (1) (the "Budget" page; available to operators and administrators on desktop only).

   ![Budget page: (1) Budget Allocation in the sidebar, (2) Year and Month fields beside the Unit field, (3) Allocate button](/static/img/allocate-filters-payment-module.webp)

2. Select **Year**, **Month** (2), **Unit**, and **Project** if the budget is allocated by project.

3. Click **Allocate** (3) to open the "New allocation" table for the selected period: rows represent budget items, and columns represent units. Leave a cell blank to keep its value unchanged; enter 0 to allocate zero. For project-based allocation, select **Project** first ("Select a project to get started.").

4. Enter the amounts (4), then click **Save N changes** (4) (or **Cancel**).

   ![New allocation table for period 11-2026: rows represent budget items, columns represent units; (4) an amount field and the Save N changes button](/static/img/allocate-new.webp)

5. To edit or delete an existing row, use **Edit allocation** or **Delete allocation** on that row (deletion cannot be undone).

6. To enable or disable project-based allocation, click the arrow next to **Allocate** → **Budget allocation dimensions** (Budget Item and Unit are always enabled). To enter multiple rows using Excel, see [Allocation import](import-allocations.md).

## Troubleshooting

- For negative amounts, duplicate combinations, or a missing project, see [Allocation import rules](overview.md#allocation-import-rules). If there are no budget items or projects ("There are no active budget items."): add them in [Add or edit a list record](../master-data/manage-list.md).

## Related

- [Open Monthly Budget Plan](../reports/budget-and-payment-reports.md#open-monthly-budget-plan) — Open Reports → Monthly Budget Plan in the sidebar, select a year, and review the allocated amounts for each month by unit or budget item.
