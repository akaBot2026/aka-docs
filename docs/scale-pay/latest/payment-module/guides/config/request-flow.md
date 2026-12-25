---
title: "Request types"
description: "Administrators configure the Request Flow tab of a request type: adding fields, the Expense Breakdown step, required documents, reconciliation, and publishing."
id: request-flow
sidebar_label: Request flow
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Request types

The **Request Flow** tab of a request type decides what the requester must fill in, which documents they attach, and which rules those documents are checked against. This guide walks through the whole tab, from adding a field to publishing.

> Company names, fields, rules, and values in the screenshots are sample data. The numbers in the orange circles on the screenshots match the numbers in parentheses in the text next to them.

## Contents

1. [Before you start](#1-before-you-start)
2. [Open the Request Flow tab](#2-open-the-request-flow-tab)
3. [Work with field groups](#3-work-with-field-groups)
4. [Add and edit a field](#4-add-and-edit-a-field)
5. [Expense Breakdown step](#5-expense-breakdown-step)
6. [Required documents and reconciliation](#6-required-documents-and-reconciliation)
7. [Payment, Settlement, and Review steps](#7-payment-settlement-and-review-steps)
8. [Save and publish](#8-save-and-publish)
9. [Complete example](#9-complete-example-add-a-contract-number-to-a-contract-purchase)
10. [Common errors](#10-common-errors)

---

## 1. Before you start

**Required role:** **Operations** or **Administrator**. The Member role does not see the Configuration menu.

**Prepare first:**

- A list of the information to collect, and which items are required.
- The document types and master data you will use (suppliers, budget items, and so on) already exist in **Shared Master Data**.
- On the **Settings** tab, the **Type** decides which steps the flow has, and **Has invoice** decides whether the Expense Breakdown step includes an invoice section. Set these two first.

**Steps for each Type:**

| Type                  | Steps the requester goes through                                    |
| --------------------- | ------------------------------------------------------------------- |
| Payment               | Overview → Expense Breakdown → Payment → Review                      |
| Advance               | Overview → Expense Breakdown → Payment → Review                      |
| Prepaid payment       | Overview → Expense Breakdown → Payment → Review                      |
| Advance-based payment | Overview → Expense Breakdown → **Settlement** → Payment → Review     |

You cannot add, remove, or reorder these steps. You only configure the content inside each step.

**When do changes take effect?** There are three levels. If you skip one, the change does not reach users:

| Action        | Where                  | Result                                                   |
| ------------- | ---------------------- | -------------------------------------------------------- |
| **Apply**     | Field Properties panel | Puts your edit into the page, **not saved yet**          |
| **Save**      | Bar at the bottom      | Saves to the draft; new requests **do not use** it yet   |
| **Publish**   | Top-right corner       | Creates the version used for requests created from now on |

---

## 2. Open the Request Flow tab

1. In the sidebar, under **Configuration**, select **Request Types** (1).
2. Click the pencil icon (2) on the row of the type you want to edit. To create a new type, click **Add Request Type**.

![Request Types page: (1) Request Types in the sidebar, (2) pencil icon to edit a type](/static/img/luong-de-nghi-01-danh-sach-loai-de-nghi.png)

3. Select the **Request Flow** tab (1 in the image below).
4. Click a step to open it. Only one step can be open at a time; opening another step collapses the open one.

![Request Flow tab: (1) selected tab, (2) Overview step, (3) Expense Breakdown step, (4) Payment step, (5) Review step](/static/img/luong-de-nghi-02-tab-luong-de-nghi.png)

| Step                          | What you can configure                                                                 |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| (2) **Overview**              | General information about the request: purpose, requester, approving unit, and so on   |
| (3) **Expense Breakdown**     | General information for the breakdown, fields for each expense line, document set, reconciliation rules |
| (4) **Payment**               | Payment method and payee information                                                   |
| (5) **Review**                | Nothing to configure; this step summarizes the steps above                             |

The small line under each step name shows what the step contains, for example "13 fields · 2 documents · 0 rules". When reconciliation is turned off, the rule count always shows 0, even though the rules are kept.

---

## 3. Work with field groups

Each step contains one or more **field groups**, and each group contains **fields**. The preview looks like the form the requester will see, but you cannot enter data in it. Click a field to edit its configuration.

![Overview step: (1) group drag handle, (2) group name, (3) Add Field button, (4) delete group button, (5) a field, (6) "Show when" label](/static/img/luong-de-nghi-03-buoc-tong-quan.png)

| No. | Element            | How to use it                                                                                                  |
| --- | ------------------ | -------------------------------------------------------------------------------------------------------------- |
| (1) | Drag handle        | Drag to reorder groups, or select the handle and press **Alt + ↑ / ↓**                                        |
| (2) | Group name         | Click the name and type a new one                                                                              |
| (3) | **Add Field**      | Adds a field to the end of this group; see [section 4](#4-add-and-edit-a-field)                               |
| (4) | Trash icon         | Deletes the whole group and the fields in it. A dimmed button means the group contains system fields and cannot be deleted |
| (5) | Field              | Click to open **Field Properties**. A red * means the field is required                                       |
| (6) | **Show when …** label | The field appears only when this condition is true                                                          |

### Add a field group

1. Click **Add Field Group** (1) at the end of the group list.
2. The new group is named "New field group". Click the name (2) and rename it, for example "Purchase information".
3. Click **Add Field** (3) to add the fields you need.
4. The new group comes with a "Text field" (4). Click it to edit, or delete it if you do not need it.

![Newly added field group: (1) Add Field Group, (2) group name, (3) Add Field, (4) default text field](/static/img/luong-de-nghi-04-them-nhom-truong.png)

The **Expense Breakdown** and **Payment** steps have two areas, so the button names where the group will be added, for example **Add Field Group to Beneficiary**.

### Undo deletions

Deleting a field or group **does not ask for confirmation**. A notification with an **Undo** button appears so you can restore it. If the notification has closed and you have not clicked **Save**, use **Discard Unsaved Changes** at the bottom of the page, but all other unsaved changes are lost too.

### Fields that cannot be deleted

The system reads the following fields by code, so they cannot be deleted. You can still change their labels.

| Step            | Field code          | Used for                                                       |
| --------------- | ------------------- | -------------------------------------------------------------- |
| Overview        | `title`             | Shows the request name in the list and on the detail page      |
| Overview        | `requesterId`       | Determines the approver based on the requester                 |
| Overview        | `approvalOrgUnitId` | Determines the approver based on the approving unit            |
| Expense Breakdown | `taxTypeId`       | Calculates the invoice payment total from the pre-tax amount   |
| Payment         | `paymentMethodId`   | Determines the next steps of the request                       |

Other fields marked as system fields are also locked against deletion, with the reason "System field, cannot be deleted."

---

## 4. Add and edit a field

### 4.1. Choose a field type

Click **Add Field** in the group where you want the field, then choose a template in the **Select Field Type** dialog. The new field is added to the end of the group.

![Select Field Type dialog with templates: Text, Table, Note, Amount, Date, Yes / No, Dropdown, Supplier, Budget Item, Accounting Account, Bank](/static/img/luong-de-nghi-05-chon-loai-truong.png)

| Template                                                              | Use when                            | Example              |
| --------------------------------------------------------------------- | ----------------------------------- | -------------------- |
| Text                                                                  | A single line of text               | Contract number      |
| Note                                                                  | Multiple lines of text              | Reason for urgent purchase |
| Amount                                                                | A monetary value                    | Contract value       |
| Date                                                                  | A single date                       | Contract signing date |
| Yes / No                                                              | A checkbox                          | Accepted             |
| Dropdown                                                              | A few fixed options you enter yourself | Purchase method   |
| Supplier, Budget Item, Accounting Account, Bank                       | Choose from shared master data      | Supplier             |
| Table                                                                 | Many rows, many columns             | List of items purchased |

Beyond these templates, after adding a field you can change its **Field Type** to **Number**, **User**, **Organization Unit**, or **Calculated**. The **Lookup** type lets you choose another list in the **List** box.

### 4.2. Fill in field properties

Click the newly added field to open the **Field Properties** panel.

![Field Properties panel for Contract number: (1) Label, (2) Storage code, (3) Field type, (4) Default value, (5) Required and Read-only, (6) Width, (7) Placeholder text, (8) Help text](/static/img/luong-de-nghi-06-thuoc-tinh-truong.png)

| No. | Property                  | Meaning                                                                                                    |
| --- | ------------------------- | ---------------------------------------------------------------------------------------------------------- |
| (1) | **Label**                 | The field name users see. You can change it at any time                                                    |
| (2) | **Storage code**          | The system name used to store the data. Must be unique within its area. **Locked after publishing**       |
| (3) | **Field type**            | The data type                                                                                              |
| (4) | **Default value**         | A value pre-filled when a request is created. Some field types do not have this option                     |
| (5) | **Required**, **Read-only** | Required: must be filled in before the request can be submitted. Read-only: shown, but users cannot edit it |
| (6) | **Width**                 | Half width (two fields per row) or Full width                                                              |
| (7) | **Placeholder text**      | Faded text inside the box when it is empty, for example "e.g. HD-2026-001"                                 |
| (8) | **Help text**             | A guidance line shown under the box                                                                        |
| –   | **Field group**           | Moves the field to another group in the same area (scroll down to see it)                                 |
| –   | **Show when**             | See [section 4.4](#44-show-a-field-only-when-needed)                                                       |

When you are done, click **Apply**. If you click **Close** after making changes, the system asks you to confirm before discarding them.

> **Set the storage code right away.** The code is generated from the template name when you add the field (for example `textField1`) and **does not change automatically with the label**. Change it to a meaningful name such as `contractNumber` before the first publish. After that the code is locked, because requests that have already been saved store data under this code. Also set the code before you use the field in a condition or reconciliation rule, because those places point to the old code and do not update automatically.

> **Avoid making a field both Required and Read-only without a default value**, except for system fields that fill themselves in. Users will not be able to enter a value.

### 4.3. Dropdown options

For the **Dropdown** type, declare each option:

1. Click **Add Option** (3) for each row you need.
2. Enter the **Value** (1): the code stored in the data. Keep it short, without accents, and unique. For example `contract`.
3. Enter the **Label** (2): the text users see. For example "By contract".
4. Check **Required** (4) if users must choose an option.
5. Click **Apply** (5).

![Option setup for the Purchase method field: (1) Value column, (2) Label column, (3) Add Option, (4) Required, (5) Apply](/static/img/luong-de-nghi-07-danh-sach-lua-chon.png)

Drag the handle at the start of a row to reorder options. If you set a **Default value**, it must be one of the options.

Changing a field from Dropdown, Lookup, or Table to another type deletes the options, list, or columns you declared. The system asks you to confirm before deleting.

### 4.4. Show a field only when needed

Use **Show when** to hide a field until it is relevant. For example: only ask for "Contract number" when "Purchase method" is "By contract".

1. Open the field to hide (Contract number) and scroll down to **Show when**.
2. Select the deciding field (1): Purchase method.
3. In the **Equals** box (2), select the value that shows the field: By contract.
4. Click **Apply**. To make the field always visible again, click the **×** (3).

![Show when condition for Contract number: (1) deciding field Purchase method, (2) value By contract, (3) button to remove the condition](/static/img/luong-de-nghi-08-dieu-kien-hien-thi.png)

The field is labeled "Show when Purchase method = By contract" (1). When you hover over the field, a drag handle and a delete button appear on the right (2). The bar at the bottom reminds you to **Save** (3).

![Contract number field after applying: (1) condition label, (2) drag handle and delete button, (3) Save button](/static/img/luong-de-nghi-09-truong-sau-khi-ap-dung.png)

Rules for conditions:

- Each field has **one** condition, and it only compares for **equality**.
- You can select a field in the same area, a field from **earlier** steps, or the **Budget › By project** setting. You cannot select a field from a **later** step.
- A Table field cannot be used as a condition. A field on an individual expense line can only be used by another field on that same line.
- A required field that is hidden does not require the user to fill it in.

### 4.5. Table fields

Use **Table** when the user needs to enter many rows with the same structure, for example a list of items purchased.

1. Enter the **Column name** (1).
2. Select the column **Type** (2): Text, Number, Currency, Date, Dropdown, Lookup, and so on.
3. Check **Required** (3) if cells in this column must have a value.
4. Click **Add Column** (4) to add the next column.
5. If you want, scroll down and set the **Add row button label**, for example "Add item". If left empty, the button reads "Add row".
6. Click **Apply**.

![Column setup for the Items purchased table: (1) column name, (2) column type, (3) required column, (4) Add Column](/static/img/luong-de-nghi-10-truong-bang.png)

Limits:

- A table can only be placed in Overview, Expense Breakdown general information, or Payment. It cannot be placed inside an individual expense line or the Beneficiary section.
- A table must have at least one column. A Lookup column must have a list selected.
- Each table accepts up to 200 rows.

---

## 5. Expense Breakdown step

This step has two areas:

- **Expense Breakdown general information**: asked once for the whole breakdown.
- **Individual expense lines**: repeated for each expense. **Expense description** and **Total amount** are always available on each line, so you do not need to create them.

Add groups and fields the same way as in sections 3 and 4. The two parts below exist only in this step.

### 5.1. Split one expense across multiple departments

Turn on **Allow multiple allocation lines** (1) in the group that contains the Budget Item field (the default group is "Allocation"). An expense can then be split across several lines, each with its own budget item, cost center, and amount. The lines must add up to the expense amount.

![Allocation group: (1) Allow multiple allocation lines toggle, (2) Add Field Group to Individual expense lines](/static/img/luong-de-nghi-11-phan-bo.png)

- A group with this toggle on must contain both the **Budget Item** and **Cost Center** fields.
- Once it is on, these two fields cannot be used as conditions in the Approval Flow tab.
- Use button (2) to add a new group to each expense line.

### 5.2. With and without invoice

This section only appears when **Has invoice** is turned on in the Settings tab. An expense line with an invoice and an expense line without an invoice are two different forms. In the right-hand column (1), choose how each group appears:

![Invoice and no-invoice layout section: (1) layout selector for the Invoice, Supplier, and Allocation groups](/static/img/luong-de-nghi-12-dang-hoa-don.png)

| Option                  | Group appears on             | Suitable for             |
| ----------------------- | ---------------------------- | ------------------------ |
| **Both layouts**        | Every expense line           | Allocation               |
| **Only with invoice**   | Lines with an attached invoice | Invoice, Supplier       |
| **Only without invoice** | Lines without an invoice    | Reason for no invoice    |

Fields that receive data read from the invoice (number, date, type, invoice series) have a note "This field receives data read from the invoice." in their properties. You can delete them, but the data read from the invoice will have nowhere to appear on the form.

---

## 6. Required documents and reconciliation

This section is at the bottom of the **Expense Breakdown** step. Click **Required Documents & Reconciliation** (1) to open it.

![Required Documents & Reconciliation section: (1) header to expand, (2) document type selector, (3) Required, (4) Add Document Type, (5) Enable Reconciliation](/static/img/luong-de-nghi-13-bo-chung-tu.png)

### 6.1. Set up the document set

These are the documents that **each expense** must include.

1. Click **Add Document Type** (4).
2. Select the type in the box (2). The list comes from the document types in use in the master data; a type already used on another row does not appear again.
3. Check **Required** (3) if the request cannot be submitted without this document.

The **Required** checkbox is greyed out and always checked when a required reconciliation rule uses that document. To uncheck it, change the rule first.

### 6.2. Turn on reconciliation

Turn on **Enable Reconciliation** (5) to have the system check documents against the rules below before the request can be submitted. Once it is on, each expense must be reconciled before the request can be submitted.

When reconciliation is turned off, the rules are hidden but **kept**. Turn it back on to use them again.

If the company reconciles through **Akabot Pay**, the request type must have 2 to 6 document types, at least one required rule, and no more than 20 rules before it can be published.

### 6.3. Write a rule

1. Click **Add Rule**, then enter the **Rule name** (1). Users see this name in the reconciliation results.
2. In the instruction box (2), write what to check in ordinary sentences.
3. Type **@** where you need a value, then select one from the list (3). Keep typing to filter, for example `@total invoice`. Press **Enter** to insert it.

![Writing a reconciliation rule: (1) rule name, (2) instruction box showing @inv, (3) list of values from the Invoice document](/static/img/luong-de-nghi-14-chen-bien.png)

The list has three groups:

| Group              | Contains                                                         |
| ------------------ | ---------------------------------------------------------------- |
| **Documents**      | Documents declared in section 6.1 and each piece of information read from them |
| **Request**        | Total request amount and the fields of the request               |
| **This expense**   | The value of the expense line being reconciled                   |

> **Insert at least one value with @.** The checker only sees the values the rule names, not any other data. The hint text in the box says "optional", but when reconciliation is turned on, a rule with no instruction or no value cannot be published.

**Tips for writing rules:**

- Each rule checks one thing.
- State clearly what counts as a pass and what counts as a fail.
- Insert the exact information to compare (for example "Invoice · Total payment amount") instead of the whole document.

**Examples:**

| Rule name                                  | Instruction (the parts in square brackets are inserted with @)                                                      |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Invoice total matches the request          | The total payment amount on [Invoice · Total payment amount] must equal [Total request amount]. A difference means a fail. |
| Seller tax code matches the supplier       | The seller tax code [Invoice · Seller tax code] must match the [Tax code] of the expense line.                      |

The first example suits a request with only one expense line. If there are several lines, compare against the **Total** in the **This expense** group instead, because each line is reconciled separately.

### 6.4. Manage rules

![Finished rules: (1) Add Rule, (2) menu with Add Shared Rule and Copy from Request Type, (3) Required, (4) Convert to shared, (5) delete rule](/static/img/luong-de-nghi-15-them-quy-tac.png)

| No. | Action                                      | Result                                                                                                                             |
| --- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Add Rule**                                | A rule specific to this request type                                                                                               |
| (2) | Arrow › **Add Shared Rule**                 | A link to a rule on the **Shared Rules** page. You can only edit its content on that page, and it applies to every type that links to it |
| (2) | Arrow › **Copy from Request Type**          | Copies the rules you select from another type. A specific rule becomes an independent copy; a shared rule stays a link             |
| (3) | **Required**                                | If this rule fails, the request cannot be submitted                                                                                |
| (4) | **Convert to shared**                       | Moves the rule into the shared library and links to it. **Saves all pending changes on the page immediately**                     |
| (5) | Trash icon                                  | Deletes the rule. For a shared rule, this only removes the link                                                                    |

Within one request type, rule names must be unique.

### 6.5. Look up invoices on the tax authority system

Turn on **Look up invoices on the tax authority system** (1) to check each expense's invoice on hoadondientu.gdt.gov.vn. Check **Required** (2) if the result must pass.

![Tax authority invoice lookup: (1) toggle on, (2) Required](/static/img/luong-de-nghi-16-tra-cuu-hoa-don.png)

- It only appears when reconciliation is turned on, and it only applies to Vietnamese e-invoices.
- It checks three things: the seller is active, the invoice has been reported as issued, and the seller's digital signature is valid. Checking the digital signature requires the invoice's XML file.
- The document set must include **Invoice**. If it does not, the system asks "Add invoice to the document set?" Click **Add and turn on**. Removing Invoice from the document set also turns off the lookup.

---

## 7. Payment, Settlement, and Review steps

### Payment

![Payment step: (1) Payment method group, (2) Beneficiary group](/static/img/luong-de-nghi-17-buoc-thanh-toan.png)

- **Payment** area (1): information asked once for the whole request. The **Payment method** field cannot be deleted.
- **Beneficiary** area (2): repeated for each person who receives money.

The list of payment methods and payee types that can be selected is not here. It is in the **Settings** tab, under **Payment**.

### Settlement

Only available for the **Advance-based payment** type. This step shows a fixed table of the advances, so there is nothing to configure.

### Review

Summarizes the steps above so the requester can check them before submitting. There is nothing to configure.

---

## 8. Save and publish

![Page with unsaved changes: (1) issues to fix, (2) Unsaved label, (3) dot on a tab with edits, (4) Discard Unsaved Changes, (5) Save, (6) Publish button disabled](/static/img/luong-de-nghi-18-luu-va-van-de.png)

1. **Check the status.** The **Unsaved** label (2) and the dot on the tab (3) show that there are unsaved changes.
2. **Save.** Click **Save** (5). To discard everything that has not been saved, click **Discard Unsaved Changes** (4). The last saved draft stays as it is.
3. **Fix issues.** If a line says "N issues to fix before publishing", click it to open the list, then click each issue (1). The page takes you to the exact place to fix. You can still save while issues remain, but you cannot publish. After fixing, click **Save** again.
4. **Publish.** The **Publish** button (6) unlocks once you have saved and there are no issues. Click it.
5. **Confirm.** Click **Publish** (1 in the image below). On success, "Published vN." appears.

![Publish confirmation dialog for this request type: (1) Publish button](/static/img/luong-de-nghi-19-phat-hanh.png)

**Which requests does publishing affect?**

| Request                     | Version used           |
| --------------------------- | ---------------------- |
| Created after publishing    | New version            |
| Unsubmitted draft           | New version            |
| Submitted, in progress      | Keeps the version at submission |
| Returned, then resubmitted  | Keeps the old version  |

Because drafts move to the new version, someone who is partway through a draft may see extra required fields. Let people know before making major changes.

**Go back to an earlier version:** click **History**, select the version, click **Restore**, then **Save** and **Publish**.

---

## 9. Complete example: add a contract number to a contract purchase

**Requirement:** the requester selects a purchase method. If the purchase is by contract, they must enter the contract number.

1. Open **Configuration › Request Types**, click the pencil icon on the type to edit, select the **Request Flow** tab, and open the **Overview** step.
2. In the "General information" group, click **Add Field › Dropdown**. Click the new field and enter:
   - Label: `Purchase method`
   - Storage code: `purchaseMethod`
   - Options: `direct` – Direct purchase, `contract` – By contract
   - Required: yes
3. Click **Apply**.
4. Click **Add Field › Text**. Click the new field and enter:
   - Label: `Contract number`
   - Storage code: `contractNumber`
   - Required: yes
   - Placeholder text: `e.g. HD-2026-001`
   - Help text: `Enter the number printed on the first page of the contract.`
   - Show when: Purchase method, **Equals** By contract
5. Click **Apply**, then **Save**, then **Publish**.
6. **Check:** create a draft request of this type.
   - Choose "Direct purchase": the Contract number field does not appear.
   - Choose "By contract": the field appears and must be filled in.
   - Delete the draft after testing.

---

## 10. Common errors

### Changes have no effect

| Symptom                                       | Cause and fix                                                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| The page does not change after editing a field | You did not click **Apply** in the Field Properties panel                                                     |
| Users do not see changes after saving         | You have not **Published** yet. The label at the top says "Unpublished changes"                               |
| Submitted requests do not have new fields     | Expected: submitted requests keep the version from when they were submitted                                    |
| A field does not appear when creating a request | Check **Show when**, and the **Has invoice layout** section if it is a field on an expense line               |
| Cannot change Storage code                    | The field has been published or is a system field. If you need a different code, create a new field           |
| The Has invoice layout section is missing     | Turn on **Has invoice** in the Settings tab                                                                    |
| The Publish button is greyed out              | Hover over it to see the reason: unsaved changes or issues still to fix                                       |

### Issues that block publishing

| Message                                                                                 | How to fix                                                                       |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Missing required system field: "…"                                                      | Restore that field from an earlier version in **History**                        |
| Two fields have the same code "…"                                                       | Change the Storage code of one of them                                           |
| The field "…" has no lookup list selected.                                              | Open the field and select a **List**                                             |
| The default value of "…" is not one of the options.                                     | Choose a valid default value, or set it to "None"                               |
| The field "…" depends on a field that no longer exists.                                 | Select a new field or remove **Show when**. Usually caused by deleting or renaming the other field's code |
| The field "…" depends on a field in a later step or cannot be compared.                 | Select a field from the same area or an earlier step                             |
| The table "…" has no columns.                                                           | Add at least one column                                                          |
| The group "…" allows multiple lines but is missing the budget item or cost center field. | Add both fields, or turn off **Allow multiple allocation lines**                 |
| A document in the document set must have a name.                                        | Select a document type for the empty row, or delete the row                      |
| Two documents have the same name "…"                                                    | Delete one row                                                                   |
| The document "…" is used by a required reconciliation rule, so it must be a required document. | Add that document to the document set                                  |
| Invoice lookup with the tax authority is on, but the document set has no invoice.       | Add **Invoice** to the document set, or turn off the lookup                      |
| A reconciliation rule must have a name.                                                 | Enter a name, or delete the empty rule                                           |
| The reconciliation rule "…" must have an instruction.                                   | Write an instruction for the rule                                                |
| The reconciliation rule "…" must use at least one variable…                             | Type **@** and insert at least one value                                         |
| Two reconciliation rules have the same name "…"                                         | Rename one of them                                                               |
| The shared reconciliation rule "…" has been archived. Remove this link.                 | Remove the link, or restore the rule on the **Shared Rules** page                |

The issue list may include errors from both the **Settings** tab and the **Approval Flow** tab. The tab name is shown at the start of each line.
