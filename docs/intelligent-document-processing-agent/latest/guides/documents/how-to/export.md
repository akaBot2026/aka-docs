---
title: "Export confirmed results"
description: "Download a confirmed document's extracted data as XML, CSV, XLSX or JSON."
id: export
sidebar_label: "Export confirmed results"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Export confirmed results

**Required permissions:** `jobs.read`

## Before you start

- **[Only confirmed documents can be exported](../../../reference/documents/export-confirmed-only.md)**\
  Export is available only for documents with status Confirmed.
- **[Data retention policy](../../../reference/pipeline/retention.md)**\
  Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline.

## Steps

1. Open **Documents** and find the Confirmed document.
2. Open its row menu (…) and choose **Export...**.
3. Under **Export Format**, choose XML, CSV, XLSX or JSON.

   ![Export Document dialog: (3) Export Format selector, (4) Export button](/static/img/scale-xtract/documents/export-dialog.webp)

4. Click **Export**. The file downloads and the toast "Document exported." appears.

## Prerequisites to check

- [Document is confirmed](../../../troubleshooting/documents/confirmed.md) — The document's extracted data has been approved and its status is Confirmed.

## Used in these guides

- [Download extraction results as a file](../export-results.md) — Export a confirmed document's extracted data as XML, CSV, XLSX or JSON.
