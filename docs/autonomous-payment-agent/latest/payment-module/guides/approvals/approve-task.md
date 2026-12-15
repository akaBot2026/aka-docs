---
title: "Approving requests"
description: "The approver handles a task assigned to them in Tasks to Do."
id: approve-task
sidebar_label: Approving requests
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Approving requests

The approver handles a task assigned to them in Tasks to Do.

**When to use:**

- The user sees the notification "A request needs my approval" and wants to approve it.
- The user has a pending approval step and wants to approve it.

You have an approval step assigned to you and want to approve the request.

## Before you start

- **[Approval action rules](overview.md#approval-action-rules)** — Returning requires a reason; delegating requires selecting another recipient; rejecting does not require a reason; approval may require a signature.

## Steps

1. Open **Tasks to Process** in the sidebar. The "My Tasks" page opens on the **Pending** tab (1).

   ![My Tasks page: (1) Pending tab, (2) Search box, (3) Approve button at the end of the row](/static/img/approve-task-list-payment-module.webp)

2. Find the task using the **Search** box (2), or use the **All Tasks**, **All Departments**, and **All Due Dates** filters if needed.

3. Click **Approve** (3) at the end of the row, or click the request to open its details page and then click **Approve** on the "Your Tasks" card (in the list, a dialog asks "Approve `{code}`?").

4. If the step has required custom fields, fill them in first (the Approve button stays disabled until all required fields are filled in). If the step allows budget allocation adjustments and you need to change a line item or cost center, follow [Allocation in approval](adjust-allocation.md) before approving.

5. If the **Sign Approval** dialog appears, enter your **Signing Password** (and **Reason** if required), then click **Sign and Approve**. If you see "Complete your signing profile first.", click **Go to Profile** to set up your signature, then return.

6. If no signing dialog appears, confirm the approval in the dialog (**Reason** is optional): click **Accept** (6) in the dialog opened from the list, or **Confirm** on the details page.

   !["Approve \{code\}?" dialog opened from the list: optional Reason field and (6) Accept button](/static/img/approve-task-dialog.webp)

## Troubleshooting

- If a reason is required, delegation is needed, or signing is locked, see [Approval action rules](overview.md#approval-action-rules).
- To return or reject the request, or delegate the task instead of approving it, see [Return a request](return-or-reject.md#return-a-request), [Reject a request](return-or-reject.md#reject-a-request), and [Delegate a task](delegate-task.md).

## Related

- [Set up your signature and signing password](../profile/set-signature.md#result) — Your profile must have a signature image and signing password for approval steps that require a signature.
