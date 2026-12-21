---
title: "Requests"
description: "Create a payment request, add expenses and documents, check the budget, then submit it for approval."
id: overview
sidebar_label: Requests
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Requests

Create a payment request, add expenses and documents, check the budget, then submit it for approval.

## Pages in this section

- [Creating a request](create-draft.md) — The user wants to create a new payment request and save it as a draft.
- [Expenses from invoices](add-invoice-expense.md) — Users have invoices (XML, PDF, or images) or invoices already in Invoice Management and want each invoice converted into a prefilled expense line.
- [Bundle import](import-bundle.md) — Users have multiple invoices and supporting documents and want to create expense lines at the same time.
- [Shared documents](add-documents.md) — Users want to attach a contract, quotation, or payment notice that applies to every expense line in a request.
- [Bulk allocation](apply-expense-defaults.md) — The creator wants every expense line on a request to use the same Budget Item, Cost Center (and Project), without selecting each line individually.
- [Budget check](check-budget.md) — Users want to know whether the request they are drafting exceeds the allocated budget.
- [Submitting requests](submit.md) — The creator has finished filling out the request and wants to submit it for approval.
- [Returned requests](resubmit-returned.md) — The creator has a returned request and wants to make changes before resubmitting it to the approver.
- [Cloning requests](clone-request.md) — The requester has a rejected request that they cannot edit and wants to recreate it using the original content.

## Upload limits

Add from invoices: up to 50 invoices per upload; import a document bundle: up to 50 files and 100 MB; files uploaded to the assistant: up to 10 MB.

**Add from invoices**: The Upload tab accepts .xml, .pdf, .docx, and image files, with a limit of 50 files per upload. Any files over the limit are skipped, and a dialog displays "A maximum of 50 invoices can be uploaded at a time; N files were skipped." The Select from list tab also allows you to select up to 50 invoices at a time. **Import document bundle**: Supported formats are .pdf, .docx, .xml, .png, .jpg, .jpeg, .webp, .gif, and .zip; the limit is 50 files and 100 MB total. If you exceed either limit, the Import button is disabled ("A maximum of 50 files can be imported at a time…", "The document bundle is larger than 100 MB…"). **AI Assistant**: Each file can be up to 10 MB; each user can have up to 50 unattached files. When the limit is reached, the oldest files from other conversations are deleted to make room. You cannot upload more files to a conversation that already has 50 files. Files are automatically deleted after 24 hours by default. Reading PDFs and images requires a configured AI model; XML invoices can be read without a model.
