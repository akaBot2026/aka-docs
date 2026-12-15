---
title: "Shared documents"
description: "Users want to attach a contract, quotation, or payment notice that applies to every expense line in a request."
id: add-documents
sidebar_label: Shared documents
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Shared documents

Users want to attach a contract, quotation, or payment notice that applies to every expense line in a request.

**When to use:**

- Users want to attach a contract or quotation to the entire request.
- Users need a document that applies to every expense line.

Shared documents are attached to all expense lines and used when reconciling each line.

## Before you start

- **[Step validation](create-draft.md#step-validation)** — Each step in the creation workflow has required fields. If they are incomplete, clicking Continue displays "Please correct the highlighted fields".
- **A draft request is open.** If not, see [Start a request](create-draft.md#start-a-request).

## Steps

1. At **2 Expense Details**, click **Shared documents** (the dialog says "Attach to all N expense lines and use when reconciling each line").
2. Drag and drop files into the "Unclassified documents" area (for other documents or a file containing multiple documents; during reconciliation, the system automatically assigns each file to the correct document type), or click **Attach** for each document type (for example, "Quotation" or "Payment notification / Notice from supplier"). New files show "Upload on confirmation".
3. If a file is in the wrong section, click the **Change document type** icon on the file and select a section under **Move to** (shows "Save on confirmation"); click **Remove document** to remove the file.
4. Click **Accept** to save, or **Cancel** to discard the changes (no files will be uploaded).

## Troubleshooting

- Invoices cannot be used as shared documents (the server rejects the save). Attach an invoice to each line using **Attach invoice** or [Add an expense from an invoice](add-invoice-expense.md).
