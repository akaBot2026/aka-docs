---
title: "Export results"
description: "Only confirmed documents can be exported."
id: export-results
sidebar_label: "Export results"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Export results

Only confirmed documents can be exported.

**When to use:**

- User wants the extracted data in a spreadsheet or file

## Before you start

- **[Data retention policy](../quota/check-usage.md#data-retention-policy)** — Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.
- **[Document is confirmed](./review.md#result)** — The document's extracted data has been approved and its status is Confirmed.

## Steps

1. Open **Documents** and find the Confirmed document.
2. Open its row menu (…) and choose **Export...**.
3. Under **Export Format**, choose XML, CSV, XLSX or JSON.  ![Export Document dialog: (3) Export Format selector, (4) Export button](/static/img/scale-xtract/documents/export-dialog.webp)
4. Click **Export**. The file downloads and the toast "Document exported." appears.

## Only confirmed results are exported

The Export... action appears only for Confirmed documents. Exporting any other document fails with DOCUMENT_NOT_CONFIRMED (HTTP 409). Confirm the document in review first, or enable Auto-Approve Results on the pipeline.
