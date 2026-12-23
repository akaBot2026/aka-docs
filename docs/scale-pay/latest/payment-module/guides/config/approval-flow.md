---
title: "Approval flow"
description: "Administrators configure the Approval Flow tab of a request type: adding approval steps, choosing approvers, branching on conditions, automatic approval or rejection, and publishing."
id: approval-flow
sidebar_label: Approval flow
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Approval flow

The **Approval Flow** tab of a request type decides who approves, in what order, and when a request takes a different path. This guide walks through the whole tab, from adding an approval step to publishing.

> People, groups, steps, and amounts in the screenshots are sample data. The numbers in the orange circles on the screenshots match the numbers in parentheses in the text next to them.

## Contents

1. [Before you start](#1-before-you-start)
2. [Open the Approval Flow tab](#2-open-the-approval-flow-tab)
3. [Add, reorder, and delete steps](#3-add-reorder-and-delete-steps)
4. [Task: a step handled by an approver](#4-task-a-step-handled-by-an-approver)
5. [Condition: branching](#5-condition-branching)
6. [Auto-approve and Auto-reject](#6-auto-approve-and-auto-reject)
7. [Copy the flow from another type](#7-copy-the-flow-from-another-type)
8. [Save and publish](#8-save-and-publish)
9. [Complete example](#9-complete-example-requests-of-50-million-or-more-go-to-the-board-of-directors)
10. [Common errors](#10-common-errors)

---

## 1. Before you start

**Required role:** **Operations** or **Administrator**.

**Prepare first:**

- **Approval groups** in **Administration › Approval Groups**, each with at least one member.
- The **department head** of each unit in **Administration › Organization Structure**, if you plan to assign steps to department heads.
- The fields you will use in conditions or to choose the approver, on the **Request Flow** tab.

**Four step types:**

| Step type        | What it does                                                         |
| ---------------- | -------------------------------------------------------------------- |
| **Task**         | Waits for a person to approve, return, or reject                     |
| **Condition**    | Compares request data, then follows the YES or NO branch             |
| **Auto-approve** | Approves the request immediately and ends the flow                   |
| **Auto-reject**  | Rejects the request immediately and ends the flow                    |

**When do changes take effect?** There are three levels. If you skip one, the change does not reach users:

| Action      | Where               | Result                                                       |
| ----------- | ------------------- | ------------------------------------------------------------ |
| **Apply**   | Step settings panel | Puts your edit into the page, **not saved yet**              |
| **Save**    | Bar at the bottom   | Saves to the draft; new requests **do not use** it yet       |
| **Publish** | Top-right corner    | Creates the version used for requests submitted from then on |

---

## 2. Open the Approval Flow tab

1. In the sidebar, under **Configuration**, select **Request Types**.
2. Click the pencil icon on the row of the type you want to edit.
3. Select the **Approval Flow** tab (1).

![Approval Flow tab: (1) selected tab, (2) a step, (3) add step button, (4) Step settings, (5) Delete step, (6) Copy from…](/static/img/luong-phe-duyet-01-tab-luong-phe-duyet.png)

| No. | Element           | How to use it                                                                             |
| --- | ----------------- | ----------------------------------------------------------------------------------------- |
| (2) | A step            | Reads as "\{step name\} confirmed by \{approver\}". Click it to open its settings             |
| (3) | **+** sign        | Adds a step at exactly this position; see [section 3](#3-add-reorder-and-delete-steps)    |
| (4) | **Step settings** | Opens the settings. This button and the delete button appear when you hover over the row  |
| (5) | **Delete step**   | Removes the step from the flow                                                            |
| (6) | **Copy from…**    | Takes the flow of another type; see [section 7](#7-copy-the-flow-from-another-type)       |

A request runs from **Start** down to **End**, one step at a time. A step opens only when the previous one is done. Once all steps are complete, the request is approved.

---

## 3. Add, reorder, and delete steps

### Add a step

1. Click the **+** sign (1) at the position where you want to insert the step.
2. Select the step type: **Task** (2), **Condition** (3), **Auto-approve** (4), or **Auto-reject** (5).
3. The settings panel of the new step opens automatically. Fill it in and click **Apply**.

![Add step menu: (1) + sign, (2) Task, (3) Condition, (4) Auto-approve, (5) Auto-reject](/static/img/luong-phe-duyet-02-them-buoc.png)

### Change the order

Drag the icon at the start of the row up or down. With the keyboard, select that icon and press **Alt + ↑ / ↓**.

A step can only move within the same list. To move a step from the main flow into a branch (or the other way around), delete it and create it again in the new place.

### Delete and undo

Deleting a step **does not ask for confirmation**. Deleting a Condition also deletes every step in its two branches. To restore, click **Undo** (1) on the notification or press **Ctrl+Z**.

![Step deleted notification: (1) Undo button](/static/img/luong-phe-duyet-12-hoan-tac.png)

---

## 4. Task: a step handled by an approver

![Settings of the Contract review step: (1) Step name, (2) Approver, (3) Followers, (4) Approval signature, (5) Response time, (6) Additional fields, (7) Advanced Settings, (8) Apply](/static/img/luong-phe-duyet-03-cai-dat-cong-viec.png)

| No. | Item                   | Meaning                                                                                                                             |
| --- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Step name**          | Required. Shown on the progress bar, in the history, and in the signature box of the printed form, so keep it short and role-based  |
| (2) | **Approver**           | Who can approve this step; see [section 4.1](#41-choose-the-approver)                                                               |
| (3) | **Followers**          | People and groups who can view the request once the flow reaches this step. They do not approve and do not receive notifications    |
| (4) | **Approval signature** | See [section 4.2](#42-approval-signature)                                                                                           |
| (5) | **Response time**      | The processing deadline; see [section 4.3](#43-response-time)                                                                       |
| (6) | **Additional fields**  | Questions for the approver; see [section 4.4](#44-additional-fields)                                                                |
| (7) | **Advanced Settings**  | Two less common options; see [section 4.5](#45-advanced-settings)                                                                   |

When you are done, click **Apply** (8).

### 4.1. Choose the approver

![Ways to choose the approver: (1) User group, (2) Head of the requester's unit, (3) Head of the approving unit, (4) Person selected on the form](/static/img/luong-phe-duyet-04-chon-nguoi-duyet.png)

| No. | Option                           | Who approves                                                          | Suitable for                                    |
| --- | -------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------- |
| (1) | **User group**                   | Any **one** member of the group. One approval is enough               | Payment accounting, Board of Directors          |
| (2) | **Head of the requester's unit** | The head of the requester's unit. This is the default option          | The first approval step                         |
| (3) | **Head of the approving unit**   | The head of the unit entered in the Approving unit field              | Requests sent to another unit                   |
| (4) | **Person selected on the form**  | The person the requester selects when creating the request            | When the person in charge changes each time     |

- For (1), select the group in the box below. The small line under the box shows how many people are in the group. If this line is red, the group is empty or no longer exists.
- Option (4) is dimmed when the form has no suitable field. Go to the **Request Flow** tab, **Overview** step, add a field of type **User**, then come back and select that field. The **Requester** field is a system field, so it cannot be used.
- Need two people to both approve? Create two Task steps in a row, because one step only needs one person.

> **If no approver can be found** (the group is empty, or the unit has no head), the request can still be submitted but stops at that step with the status "No approver". Once you add a member to the group or set a department head, the request continues automatically.

### 4.2. Approval signature

| Option                   | Result                                                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **Use the request type** | Uses the shared signature setting on the **Settings** tab. The text in parentheses shows whether that setting is on or off     |
| **Required**             | This step must always be signed                                                                                               |
| **Not required**         | This step does not need a signature, even when the request type has it turned on                                              |

Signers need a signature image and a signing password in their personal profile. Remind them to [set these up](../profile/set-signature.md) before you publish.

### 4.3. Response time

Enter the number of **working days** from when the step opens. Half days such as 0.5 or 1.5 are allowed. The equivalent number of hours is shown next to the box. Leave it empty for no deadline.

The approver is reminded **once**, when 75% of the time has passed. After the deadline, the system does not send further notifications and does not approve automatically.

### 4.4. Additional fields

Use these when the approver must provide information that the requester does not know, for example the amount actually approved.

1. Open **Additional fields** and click **Add Field** (5).
2. Enter the **Title** (1) and select the **Type** (2).
3. Click **Edit** (3) to set more: required, default value, placeholder text, help text, width. For a Dropdown, declare the options here. For a Lookup, select the list here. Click **Save** in the dialog.
4. Click the trash icon (4) to delete a field.

![Additional field Approved amount: (1) Title, (2) Type, (3) Edit, (4) Delete, (5) Add Field](/static/img/luong-phe-duyet-05-truong-bo-sung.png)

- Required fields must be filled in before the step can be **approved**. They are not needed to return or reject.
- Every type can be used except **Calculated** and **Table**.
- The **Storage code** is generated from the first title and stays the same when you change the title. You can edit the code in the dialog.

### 4.5. Advanced Settings

![Advanced Settings: (1) Skip when the approver is the requester, (2) Adjust Budget Allocation](/static/img/luong-phe-duyet-06-thiet-lap-nang-cao.png)

| No. | Option                                      | When turned on                                                                                                       |
| --- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| (1) | **Skip when the approver is the requester** | The step is skipped automatically when the **only** person who can approve it is the requester                       |
| (2) | **Adjust Budget Allocation**                | The approver can edit the budget item and cost center right at this step, without returning the request. See [Allocation in approval](../approvals/adjust-allocation.md) |

> **Be careful with (1):** if every step is skipped, the request is approved as soon as it is submitted, without anyone reviewing it. Keep at least one step without this option, for example the Accounting step.

---

## 5. Condition: branching

### 5.1. Create a condition

![Condition Over 50 million: (1) Step name, (2) data to compare, (3) comparison, (4) value, (5) AND / OR, (6) Apply](/static/img/luong-phe-duyet-07-dieu-kien.png)

1. Click **+** and select **Condition**.
2. Enter a **Step name** (1) that briefly describes the condition, for example "Over 50 million".
3. Select the data (2): **Total amount** or a field of the request.
4. Select the comparison (3) and enter the value (4).
5. To add another clause, click **AND** (every clause must be true) or **OR** (one true clause is enough) (5).
6. Click **Apply** (6).

| Data type                                         | Comparisons                                                                                             |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Number, currency, date, calculated                | equals, not equal to, less than, less than or equal to, greater than, greater than or equal to          |
| Dropdown, lookup, user, organization unit, yes/no | equals, not equal to                                                                                    |
| Text                                              | equals, not equal to, is empty                                                                          |

A condition uses only **one** connector for all of its clauses. To switch from AND to OR, delete clauses until one is left, then add them again. To combine both, place another Condition inside a branch.

### 5.2. Add steps to a branch

![Condition in the flow: (1) condition row, (2) YES branch containing the Board of Directors approval step, (3) empty NO branch](/static/img/luong-phe-duyet-08-nhanh-co-khong.png)

1. Click the condition row (1) to expand or collapse its two branches. To edit the condition, hover over the row and click **Step settings**.
2. Click **+** in the **YES** branch (2) to add what happens when the condition is true.
3. Click **+** in the **NO** branch (3) to add what happens when the condition is false. Leaving it empty means the request simply continues.

After finishing a branch, the request returns to the main flow and runs the step below the condition. At least one branch must contain a step.

### 5.3. How a condition is evaluated

- A condition is evaluated **when the flow reaches it**, using the request data at that moment.
- For a field on individual expense lines or beneficiaries, the condition is true only when **every line** meets it. To check the request as a whole, use **Total amount**.
- Table fields cannot be used.
- When **Allow multiple allocation lines** is on, the Budget Item and Cost Center fields cannot be used.

---

## 6. Auto-approve and Auto-reject

These two steps end the request immediately, without waiting for anyone. They are usually placed in a branch of a condition.

![Auto-approve settings: (1) Step name, (2) Reason, (3) Followers, (4) Apply](/static/img/luong-phe-duyet-09-tu-dong-duyet.png)

1. Enter the **Step name** (1).
2. Enter a **Reason** (2) that explains why the request is approved or rejected automatically.
3. Add **Followers** (3) if needed, then click **Apply** (4).

No step can be placed **after** it in the same list. If there is one, the page shows "This step will never run: the request has already ended at the step above." and blocks publishing.

> Auto-approve also bypasses the steps **below** the condition in the main flow. Place steps that everyone must go through (for example Chief Accountant) **above** the condition.

---

## 7. Copy the flow from another type

1. Click **Copy from…** in the right corner of the tab.
2. Select the source type (1) and preview the flow (2).
3. Read the line below it. It says that every field can be used, or lists what the type you are editing does not have. You need to fix those items after copying.
4. Click **Copy flow** (3). When asked "Replace the current flow?", click **Replace**.

![Copy approval flow dialog: (1) source type, (2) flow to be copied, (3) Copy flow button](/static/img/luong-phe-duyet-11-sao-chep-luong.png)

The old flow is replaced **entirely**. You can undo this until you click **Save**. The two types are not linked: later edits to the source type do not affect the copy.

---

## 8. Save and publish

![Page with unsaved changes: (1) issues to fix, (2) Unsaved label, (3) Discard Unsaved Changes, (4) Save, (5) Publish button disabled](/static/img/luong-phe-duyet-10-luu-va-van-de.png)

1. The **Unsaved** label (2) and the dot on the tab show that there are unsaved changes.
2. Click **Save** (4). To discard everything that has not been saved, click **Discard Unsaved Changes** (3).
3. If there is a list of issues, click each one (1) to go to the place to fix. After fixing, click **Save** again.
4. Click **Publish** (5) once the button unlocks, then confirm.

| Request                    | Flow used                       |
| -------------------------- | ------------------------------- |
| Draft or new request       | New version                     |
| Submitted, in progress     | Keeps the version at submission |
| Returned, then resubmitted | Keeps the old version           |

You do not need to publish again after changing the members of an **Approval group** or a department head.

---

## 9. Complete example: requests of 50 million or more go to the Board of Directors

**Requirement:** every request goes through the department head, payment accounting, and the chief accountant. Requests of 50 million or more also go to the Board of Directors.

1. Open **Configuration › Request Types**, click the pencil icon, and select the **Approval Flow** tab.
2. Create three **Task** steps in this order:

   | Step name          | Approver                       | Response time |
   | ------------------ | ------------------------------ | ------------- |
   | Department head    | Head of the requester's unit   | 1             |
   | Payment accounting | User group: Payment accounting | 1.5           |
   | Chief accountant   | User group: Chief accountant   | 1             |

3. Click **+** at the end and select **Condition**. Name: `Over 50 million`. If: **Total amount**, **greater than or equal to**, `50,000,000`. Click **Apply**.
4. In the **YES** branch, click **+ › Task**. Name: `Board of Directors approval`. Approver: User group, Board of Directors. Approval signature: **Required**. Click **Apply**.
5. Leave the **NO** branch empty.
6. Click **Save**, then **Publish**.
7. **Check** with two test requests:
   - 49,000,000: fully approved after the Chief accountant step.
   - 50,000,000: stops at the Board of Directors approval step.

---

## 10. Common errors

### The flow does not run as expected

| Symptom                                                     | Cause and fix                                                                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| The request is stuck at "No approver"                       | The group is empty or the unit has no head. Fix it in **Approval Groups** or **Organization Structure**; the request continues automatically |
| A request in progress does not follow the new flow          | Expected: submitted requests keep the version from when they were submitted                                                            |
| A condition on expense lines does not behave as expected    | The condition is true only when every line meets it. Use **Total amount** to check the whole request                                   |
| The request is approved as soon as it is submitted          | Every step was skipped by **Skip when the approver is the requester**, or the flow reached **Auto-approve**                            |
| The approver cannot sign                                    | That person has no signature image or signing password in their profile                                                                |
| "Person selected on the form" cannot be selected            | Add a field of type **User** in the Overview step of the Request Flow tab                                                              |

### Issues that block publishing

| Message                                                                        | How to fix                                                                                          |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| The approval flow must have at least one step.                                 | Add a step                                                                                          |
| Each approval step must have a name…                                           | Open the unnamed step and enter a **Step name**                                                     |
| The step "…" is assigned to a group that no longer exists.                     | Open the step and select another group                                                              |
| The step "…" has a follower group that no longer exists.                       | Remove that group from **Followers**                                                                |
| The step "…" is assigned to a field that no longer exists.                     | Select the field again, or change how the approver is chosen                                        |
| The step "…" is assigned to the field "…", which is not a person field.        | Select a field of type **User**                                                                     |
| The step "…" is assigned to the field "…", a system field that cannot be used… | Select another field of type User                                                                   |
| The step "…" has an additional field without a name.                           | Enter a Title, or delete the field                                                                  |
| The field "…" of step "…" has no options.                                      | Click **Edit** on that additional field and add options                                             |
| The field "…" of step "…" has no list selected.                                | Click **Edit** on that additional field and select a list                                           |
| The step "…" has two additional fields with the same code "…".                 | Click **Edit** on one of them and change its Storage code                                           |
| The condition "…" has no complete clause.                                      | Select the data, the comparison, and the value                                                      |
| The condition "…" has an incomplete clause.                                    | Complete the clause, or delete it                                                                   |
| The condition "…" has no branches, so it decides nothing.                      | Add a step to the YES or NO branch, or delete the condition                                         |
| The condition "…" compares with the field "…", which no longer exists.         | Select the field again. Usually caused by deleting the field or changing its code in Request Flow   |
| … this field is a table and cannot be used in a condition.                     | Select another field                                                                                |
| … expenses allow multiple allocation lines…                                    | Select another field, or turn off **Allow multiple allocation lines**                               |
| No step can follow the step "…": the request has already ended there.          | Delete or move the steps after Auto-approve / Auto-reject                                           |

---

**See also:** [Request flow](request-flow.md) · [Payment request form](payment-request-form.md)
