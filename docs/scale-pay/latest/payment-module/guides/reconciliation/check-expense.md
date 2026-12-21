---
title: "Expense reconciliation"
description: "The requester wants the system to match invoices with their supporting documents before submission."
id: check-expense
sidebar_label: Reconciliation
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Expense reconciliation

The requester wants the system to match invoices with their supporting documents before submission.

**When to use:**

- The user wants to check whether an invoice matches its quotation.
- The user wants to reconcile supporting documents before submission.

Check the supporting documents for each expense against the rules for the request type.

## Before you start

- **[Step validation](../requests/create-draft.md#step-validation)** — Each step in the creation workflow has required fields; if any are missing, clicking Continue displays "Please fix the highlighted fields."
- **An expense request draft is open.** If not, see [Start a request](../requests/create-draft.md#start-a-request).

## Steps

1. Do this only when reconciliation is enabled for the request type (Settings → Request Types → **Request Flow** tab → Expense List step → Reconciliation section → **Enable reconciliation**). When disabled, the expense table does not have a **Reconciliation result** column. The Payment type in the sample data has reconciliation enabled and looks up invoices on the e-invoice portal.
2. Attach a document to the expense row (the button is disabled and shows the hint "Attach a file to reconcile" when the row has no file).
3. In the **Reconciliation result** column, click **Reconcile** for the row.
   - To run reconciliation for multiple rows: click the arrow next to **Add Expense** (on mobile: the ⋯ menu), then select **Reconcile in Bulk**. Only expenses that have not been reconciled or whose data has changed are processed (if nothing needs to be processed, the message "All expenses have been reconciled using the latest data." appears).
   - Note: the system also runs reconciliation automatically when an invoice finishes processing and is added to a row, and when you open step **4 Review** (for expenses with files that have not been reconciled or whose data has changed).

4. Wait for "Reconciling…". The table updates automatically when results are available, including if you reload the page or open it on another device. Results are shown as "Passed", "N items to review", "N items to resolve", "Failed", or "Error". Before reconciliation runs, the result is "Not reconciled".
5. Click a result to open the **Reconciliation results** dialog with the **Overview**, **Documents**, and **Reconciliation** tabs (and the **Invoice** tab when invoice lookup is enabled: "Taxpayer is active", "Invoice issuance has been announced", and "Verify the seller's digital signature"). Click **Reconcile again** to rerun reconciliation after editing a document.

## Troubleshooting

- Reconciliation cannot run: "Unable to reconcile — please try again." Expenses that have not been reconciled, are currently being processed, have errors, or have been edited since the last reconciliation will block submission (Review shows "Not eligible"): see [Submission requirements](../requests/submit.md#submission-requirements). A failed mandatory rule also blocks the **Continue** button in the Expense List: see [Step validation](../requests/create-draft.md#step-validation).

## Related

- [Expenses from invoices](../requests/add-invoice-expense.md) — In the Expense List step, select Add from Invoice, upload an invoice, or select one from the Invoice Management list; each invoice becomes an expense row.
