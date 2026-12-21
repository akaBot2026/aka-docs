---
title: "Bulk allocation"
description: "The creator wants every expense line on a request to use the same Budget Item, Cost Center (and Project), without selecting each line individually."
id: apply-expense-defaults
sidebar_label: Bulk allocation
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Bulk allocation

The creator wants every expense line on a request to use the same Budget Item, Cost Center (and Project), without selecting each line individually.

**When to use:**

- The user has multiple expense lines with the same Budget Item and Cost Center.
- The user wants to apply one allocation to every expense line, including lines added later.

Enter the allocation once for the entire request. It will be applied to existing and subsequently added lines, and each line can still be edited individually.

## Before you start

- **[Step validation](create-draft.md#step-validation)** — Each step of the creation workflow has required fields. If any are missing, clicking Continue displays "Please fix the highlighted fields."
- **A draft request is open.** If not, see [Start a request](create-draft.md#start-a-request).

## Steps

1. In **2 Expense list**, click the arrow next to **Add expense** (on mobile: the ⋯ menu), then select **Apply to all expenses**. This option is available only for request types that include allocation (Budget item).
2. In the dialog, select the allocation values, such as **Budget item**, **Cost center**, **Project** (shown only when the budget is managed by project), or **Employee**. All fields are optional; leaving a field blank does not change any expenses.
3. Click **Apply**. The values are applied to every expense row, except for fields you have edited directly on a row and fields that already had a value before you opened **Creation workflow** this time (blank fields are populated). Rows added afterward (manually, from invoices, or by importing a document bundle) start with these values.
4. Check the summary row below the **Expense list** heading (the icon and value for each field); click the settings icon at the end of the row to reopen the dialog.

## Troubleshooting

- Values are retained only for the current **Creation workflow** session: if you reopen the draft, the dialog is empty (the values already applied to expenses are retained). You can still edit each row individually; each row must still have all required fields. See [Step validation](create-draft.md#step-validation).

## Related

- [Expenses from invoices](add-invoice-expense.md) — In the Expense list step, select Add from invoice, upload an invoice or select one from Invoice Management; each invoice becomes an expense row.
- [Bundle import](import-bundle.md) — In the Expense list step, select Import document bundle and upload multiple files, a PDF, or a zip file; the system splits them into expense rows.
