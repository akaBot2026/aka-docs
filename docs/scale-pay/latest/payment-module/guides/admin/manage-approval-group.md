---
title: "Approval groups"
description: "An administrator wants to change the approver at a step in an approval flow by editing the group members."
id: manage-approval-group
sidebar_label: Approval groups
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Approval groups

An administrator wants to change the approver at a step in an approval flow by editing the group members.

**When to use:**

- A new chief accountant needs to take over approvals.
- An administrator wants to change the members of an approver group.

Approver group members receive tasks at the approval steps for a request type.

## Before you start

- **[Deletion limits](overview.md#deletion-limits)** — A group cannot be deleted while it has members or a request type has an approval step assigned to it.

## Steps

1. In the sidebar, under **Administration**, open **Approval Groups** (1).

   ![Approval Groups page: (1) Approval Groups item in the sidebar, group list with (2) + Add Approval Group button; members of the selected group are shown on the right with an Add Users button](/static/img/manage-approval-group-payment-module.webp)

2. Click **Add Approval Group** (+ button, 2) and enter a **Name** and **Description**, then click **Save**; or use the group's **Actions** menu: **Add Users**, **Edit Approval Group**, **Delete Approval Group**.

3. Select a group and click **Add Users** to add members; click the trash icon on a member's row to remove them from the group.

4. Assign the group to a step in the **Approval Flow** tab of the request type ([Publish a request type](../config/publish-request-type.md#publish-a-request-type)).

## Troubleshooting

- Cannot delete a group: see [Deletion limits](overview.md#deletion-limits).
