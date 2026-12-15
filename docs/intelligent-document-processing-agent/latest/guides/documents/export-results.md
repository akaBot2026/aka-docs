---
title: "Download extraction results as a file"
description: "Export a confirmed document's extracted data as XML, CSV, XLSX or JSON."
id: export-results
sidebar_label: "Download extraction results as a file"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Download extraction results as a file

**When to use:**

- User wants the extracted data in a spreadsheet or file

Only confirmed documents can be exported.

## Ways to do this

- [Export confirmed results](how-to/export.md) — Download a confirmed document's extracted data as XML, CSV, XLSX or JSON.

## Before you start

- **[Only confirmed documents can be exported](../../reference/documents/export-confirmed-only.md)**\
  Export is available only for documents with status Confirmed.

## Steps

1. Check that [Document is confirmed](../../troubleshooting/documents/confirmed.md).
   In Documents, the document's status badge is Confirmed (green).
   If this requirement is not met: follow [Review and confirm extracted data](how-to/review.md).
2. [Export confirmed results](how-to/export.md)
   1. Open **Documents** and find the Confirmed document.
   2. Open its row menu (…) and choose **Export...**.
   3. Under **Export Format**, choose XML, CSV, XLSX or JSON.

      ![Export Document dialog: (3) Export Format selector, (4) Export button](/static/img/scale-xtract/documents/export-dialog.webp)

   4. Click **Export**. The file downloads and the toast "Document exported." appears.

## Notes

- **[Data retention policy](../../reference/pipeline/retention.md)**\
  Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.
