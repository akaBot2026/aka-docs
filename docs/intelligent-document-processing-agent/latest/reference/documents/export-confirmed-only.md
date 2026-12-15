---
title: "Only confirmed documents can be exported"
description: "Export is available only for documents with status Confirmed."
id: export-confirmed-only
sidebar_label: "Only confirmed documents can be exported"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Only confirmed documents can be exported

**Requirement level:** Required

The Export... action appears only for Confirmed documents. Exporting any other document fails with DOCUMENT_NOT_CONFIRMED (HTTP 409). Confirm the document in review first, or enable Auto-Approve Results on the pipeline.

## Used in these guides

- [Export confirmed results](../../guides/documents/how-to/export.md) — Download a confirmed document's extracted data as XML, CSV, XLSX or JSON.
