---
title: "Allocation in approval"
description: "An approver wants to reassign a request's expense to a different budget category, department, or project before approving it."
id: adjust-allocation
sidebar_label: Allocation in approval
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Allocation in approval

An approver wants to reassign a request's expense to a different budget category, department, or project before approving it.

**When to use:**

- The approver sees that an expense is assigned to the wrong budget category or cost center.
- The approver wants to change where an expense is recorded without returning the request.

Approvers can change the cost allocation directly on the request instead of returning it to the creator. This option is available only when the approval step has this permission enabled.

## Steps

1. Open **Tasks** → the **Pending** tab, then click the request to open its details page.
2. Under **Expense Report**, open the expense line you want to edit to view its details.
3. Click **Edit Allocation**.
4. Change **Budget Item**, **Cost Center** (and **Project** when the budget is project-based). If the request type allows multiple allocation lines, edit the lines so their total matches the expense amount (each line must have an amount greater than 0, and no two lines can have the same budget item and cost center); otherwise, the amount remains unchanged.
5. Click **Save** (or **Cancel** to discard your changes). If the allocation exceeds the budget at the warning level, confirm by clicking **Save Anyway**.
6. Continue with approval as usual in [Approve a task](approve-task.md). If the allocation actually changes, the history records "budget allocation adjusted" along with the old and new allocations, the request form is sealed again with the new allocation (signatures remain unchanged), and the creator receives a notification (unless you are the creator).

## Troubleshooting

- "Cannot save when the allocation exceeds the remaining budget.": The request type has Budget Check set to Block; select a different budget item under **Edit Allocation** or reduce the amount. See [Overrun rules](../requests/check-budget.md#overrun-rules).
- **Edit Allocation** is not visible: The button is available only when you are assigned to the current step, the request is in progress, the request type has an allocation section, and **Adjust Budget Allocation** is enabled for that step. If the step does not have this permission, an administrator can enable it in [Publish a request type](../config/publish-request-type.md#publish-a-request-type) (**Approval Flow** → select the step → **Advanced Settings**) and then publish the request type. Permissions are based on the version of the request type that was submitted: requests in progress on an older version will still not have this button.

## Notes

- **[Overrun rules](../requests/check-budget.md#overrun-rules)** — Each request type sets Budget Check to Off, Warn, or Block; the default is Warn, and Payment requests are currently set to Warn.
