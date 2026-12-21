---
title: "Invoice upload"
description: "Users want to add invoice files (XML, PDF, images, or ZIP files) to Invoice Management so the system can automatically read and validate them before creating a request."
id: upload
sidebar_label: Invoice upload
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invoice upload

Users want to add invoice files (XML, PDF, images, or ZIP files) to Invoice Management so the system can automatically read and validate them before creating a request.

**When to use:**

- You have an invoice file from a supplier and want to save it in Invoice Management first, without creating a request right away.
- You have a ZIP file containing multiple invoices that you need to add to the system.
- You want to add a supplier invoice in PDF, XML, or image format to the invoice list.

Uploaded invoices are assigned to your business unit, automatically read and validated, and then held in the Not Yet Added to Payment Request tab. To read an invoice directly into a request you’re preparing, see [Expenses from invoices](../requests/add-invoice-expense.md).

## Before you start

- **[Invoice access](find-invoice.md#invoice-access)** — An uploaded invoice belongs to the uploader's unit; an invoice from Email, AkaConnect, the e-invoice portal or the APA pipeline belongs to the unit selected for its mailbox or account, or waits in **Unallocated** when no receiving unit is selected (**All units**) (see [Invoice allocation](allocate-unit.md)). The unit and its parent units can view it; administrators and operators can see all units.
- **User Uploads source is enabled** — In Invoice Management, there should be no warning saying "Upload source is disabled. Enable it again in Administration › Incoming Invoices", and there should be a "User Uploads" source card with an Upload button. For administrators: in Administration → Invoice configuration → Incoming invoices, the "User Uploads" card shows "Enabled". If not, see [Source settings](../invoice-sources/configure.md).

## Steps

1. Open **Invoice Management** (1) in the sidebar.

   ![Invoice Management page: (1) Invoice Management in the sidebar, (2) Upload button on the User uploads source card](/static/img/upload-source-card-payment-module.webp)

2. On the **User uploads** source card ("XML/PDF files uploaded by users"), click **Upload** (2). The **Upload invoices** dialog opens.

3. Drag and drop or select files (3): XML, PDF, PNG/JPEG/HEIC/HEIF images, or a ZIP file containing these formats (up to 200 files). The **Selected files** list displays each file. Invalid files show a reason; click X to remove them. To add more files, drag and drop them or click **select files** again in the **Add files** area above the list.

   ![Upload invoices dialog: (3) "Drag files here, or select files" area, (4) Upload button](/static/img/upload-dialog.webp)

4. Click **Upload** (4). A message confirms that "N invoices were submitted for reading." If all files are accepted, the dialog closes. If there are duplicate files, the dialog stays open and lists them under **Already in inbox** (the other files are still submitted). Click **Cancel** to close the dialog.

5. Track new invoices in the list. Their status updates automatically from Received → Classifying → Reading → (Looking up) → **Ready**, without refreshing the page. XML invoices are usually Ready within a few seconds; files that aren't invoices are marked **Rejected**.

## Troubleshooting

- "Already in inbox": The file duplicates an invoice already in the unit and won't be added again. Click **View** to open the existing invoice. See [Invoice file formats, size limits, and duplicates](#invoice-file-rules).
- "The upload source is turned off. Turn it on in Administration › Incoming invoices": Ask an administrator to enable the source ([Enable or disable invoice sources and save settings](../invoice-sources/configure.md)).
- If an invoice stops at Rejected, Interrupted, or Requires manual entry, see [Handle paused invoices](review-check.md#handle-paused-invoices).

## Invoice file rules

Accept XML, PDF, PNG/JPEG/HEIC/HEIF images (or ZIP files containing them), up to 200 files at 10 MB each by default. Duplicate files within an organization cannot be uploaded.

- **Formats**: .xml, .pdf, .png, .jpg, .jpeg, .heic, .heif, or a .zip file containing these files (the ZIP is extracted in the dialog). GIF and WebP are never accepted. Administrators can restrict formats under **Accepted formats** (XML, PDF, Images) for the **User upload** source. Unsupported format: "Unsupported format. Use XML, PDF, PNG, JPEG, HEIC, or HEIF."
- **File size**: 10 MB per file by default; administrators can select 5, 10, or 15 MB under **Maximum file size per file**. If the limit is exceeded: "File size exceeds N MB."
- **Quantity**: up to 200 files per upload; any additional files trigger "Exceeds the limit of 200 files."
- **Duplicates**: a file identical to an invoice already in the organization cannot be added. The dialog displays "Already in the inbox" with a **View** button that opens the existing invoice, and the duplicate upload is discarded.
- **Source disabled**: when the **User upload** source is disabled, uploads are unavailable and the system displays "The upload source is disabled. Enable it again under Admin › Incoming Invoices."

## Notes

- **[Source scope](../invoice-sources/overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.
