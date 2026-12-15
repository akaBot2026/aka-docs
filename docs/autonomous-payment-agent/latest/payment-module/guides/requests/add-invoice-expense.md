---
title: "Expenses from invoices"
description: "Users have invoices (XML, PDF, or images) or invoices already in Invoice Management and want each invoice converted into a prefilled expense line."
id: add-invoice-expense
sidebar_label: Expenses from invoices
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Expenses from invoices

Users have invoices (XML, PDF, or images) or invoices already in Invoice Management and want each invoice converted into a prefilled expense line.

**When to use:**

- Users have electronic invoice files and don't want to enter the details manually.
- Users are drafting a request and want to use invoices already processed in Invoice Management.
- Users want to convert invoices into expense lines.

Each invoice (uploaded or selected from Invoice Management) becomes an expense line in the request being drafted.

## Before you start

- **[Step validation](create-draft.md#step-validation)** — Each step in the creation workflow has required fields. If any are missing, selecting Continue displays "Please correct the highlighted fields."
- **[Upload limits](overview.md#upload-limits)** — Add from invoices supports up to 50 invoices at a time; importing a document package supports up to 50 files and 100 MB; files uploaded to the assistant can be up to 10 MB.
- **A draft request is open.** If not, see [Start a request](create-draft.md#start-a-request).

## Steps

1. In step **2 Expense Breakdown**, click the arrow next to **Add expense** and select **Add from invoices** (available only for request types that use invoices). The **Add invoices** dialog says "Each invoice becomes an expense line."
2. On the **Upload** tab, drag and drop or select invoice files (e-invoice XML, PDF, .docx, or images; multiple files at once, up to 50).
3. Or, on the **Select from list** tab, choose from invoices in Invoice Management that have finished processing and are not already in a request ("N unused invoices"). The list shows Invoice No., Supplier, date, total amount, and the **GDT** column (e-invoice portal lookup result: Valid, Invalid, Needs review). Search by invoice number, supplier, or tax ID, then select the invoices to add (up to 50 at a time; invoices already in this draft are not shown again). If the list is empty, it says "No invoices available" ([Upload invoices to Invoice Management](../invoices/upload.md) to make invoices available here).
4. Click **Add N expense lines**. The dialog displays "Uploading x/y…" or "Adding x/y…" and closes automatically when finished. Uploaded files are processed afterward (the line displays "Reading…"; PDFs take a few dozen seconds); invoices selected from the list come with their extracted data.
5. Expand a line (click the arrow at the start of the line): the label "Extracted from invoice" appears with the file name. The **Invoice**, **Supplier**, and **Allocation** sections have fields filled automatically and marked with the AI icon ("AI-extracted information"). The expense description and amount are also filled in; values you already entered are not overwritten.
6. Review and edit the fields: select a **Tax type** if you see "The invoice shows a tax rate of …, which doesn't match any tax type"; select a **Supplier** if you see "The invoice lists the supplier as: …" (users with configuration permissions also see the **Add new supplier** link). **Budget item** and **Cost center** are prefilled (based on the first line and Approving unit, or according to [Apply to all expenses](apply-expense-defaults.md)).
7. If reconciliation is enabled for the request type, the system automatically reconciles again when invoice processing is complete. See [Expense reconciliation](../reconciliation/check-expense.md).

## Troubleshooting

- "Failed to upload …", "Failed to read …", or "Failed to add invoice …": the line is kept; enter the details manually or click **Attach invoice** to attach it again. See [Upload limits](overview.md#upload-limits) for file limits.
- Invoices selected from the list are linked to the request only when the request is submitted. Until then, they remain "unused" (they are only hidden from this draft), and removing the line automatically returns the invoice to the unused list.

## Related

- [Shared documents](add-documents.md) — In the Expense Breakdown step, click Shared documents to attach files that apply to all expense lines.
