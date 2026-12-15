---
title: "Budget"
description: "Allocate budgets by period, budget item and unit, manually or from Excel."
id: overview
sidebar_label: Budget
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Budget

Allocate budgets by period, budget item and unit, manually or from Excel.

## Pages in this section

- [Budget allocation](allocate.md) — Budget managers want to set limits by period, category, and entity (and project when project-based allocation is enabled).
- [Allocation import](import-allocations.md) — Users want to bulk import budget allocations from an Excel file.

## Allocation import rules

Amounts must be non-negative; each combination can appear only once per batch; a batch can contain up to 5,000 rows; notes can contain up to 1,024 characters.

Amounts must be non-negative. When allocation by project is enabled, each row must include a project (the Project field is required in the "New Allocation" table); rows missing an enabled allocation detail (for example, Project) cannot be saved. Two rows with the same combination (period, item, unit, project) in one batch cannot be saved. A batch can contain up to 5,000 rows. When importing from Excel, the period must use the MM-YYYY format and notes can contain up to 1,024 characters; the "Apply N rows" button is available only when there are no remaining rows with errors. An allocation with a combination that already exists cannot be created either; the system reports that the allocation already exists.
