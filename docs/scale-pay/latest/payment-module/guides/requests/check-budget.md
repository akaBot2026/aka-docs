---
title: "Budget check"
description: "Users want to know whether the request they are drafting exceeds the allocated budget."
id: check-budget
sidebar_label: Budget check
sidebar_position: 7
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Budget check

Users want to know whether the request they are drafting exceeds the allocated budget.

**When to use:**

- Users are concerned that expenses may exceed the budget before they submit a request.
- Users want to see the remaining budget for expense lines in a draft.

Check each budget item and cost center.

## Before you start

- **[Step validation](create-draft.md#step-validation)** — Each step in the creation workflow has required fields. If any are missing, clicking Continue displays "Please fix the highlighted fields."
- **A draft request is open.** If not, see [Start a request](create-draft.md#start-a-request).

## Steps

1. In step **2 Expense Report**, click the arrow next to **Add expense** (on mobile: the ⋯ menu), then select **Check budget**. This option is available only when budget checking is enabled for the request type.
2. Review the "Budget check results" dialog. For each Category and Unit (and Project when the budget is project-based), it shows the Allocation, Used, This request, and Over amount, along with the "Over budget" label.
3. If the request is over budget, expand "N expense lines" below (look for the "Change category for expense line" suggestion to change the category), or leave it as is if you accept the overage.
4. Click **Close**.

## Overrun rules

Set Budget Check to Off, Warning, or Block for each request type. The default is Warning, and the Payment type is currently set to Warning.

There are three levels: **Off**, **Warning** (default), and **Block**. At the **Warning** level, the "Budget Check Result" dialog says, "The expense exceeds the allocated budget. You can submit it, but should consider the overrun." At the **Block** level, you can't submit the request (API error code `BUDGET_OVERRUN`; see [Submission requirements](submit.md#submission-requirements)). The same rule applies when an approver adjusts an allocation ([Adjust Budget Allocation During Approval](../approvals/adjust-allocation.md)): **Block** prevents saving ("Can't save because the allocation exceeds the remaining budget."), while **Warning** prompts for confirmation with a "Save Anyway" button. Set this level under Settings → Request Types → Setup → Behavior → Budget Check.
