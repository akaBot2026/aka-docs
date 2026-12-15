---
title: "Document upload rules"
description: "Uploads must be a supported file type, non-empty, at most 25 MB and 20 pages, with a file name up to 255 characters."
id: upload-rules
sidebar_label: "Document upload rules"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Document upload rules

**Requirement level:** Required

- Supported file types in the Upload Document dialog: PDF, PNG, JPG/JPEG, TIFF, TXT, DOCX and XML ("PDF, images, text, DOCX, or XML up to 25 MB").
- Maximum file size: 25 MB. Larger files are rejected (HTTP 413 in the API).
- A document can have at most 20 pages by default (set per deployment). For PDFs, the dialog counts the pages before upload: "This Document has N pages, more than the limit of 20 pages per Document. Choose a shorter Document or split it." The real page count is checked again during processing, and a longer document fails with "The document has N pages; the limit is 20".
- Empty files are rejected. File names can be at most 255 characters.
- The target pipeline must have a published version.
- For PDFs, the page count is checked against the remaining quota before upload: "This Document has N pages, but only M remain in your extraction quota. Choose a shorter Document or ask an administrator to extend the quota."

## Used in these guides

- [Extract a document through the API](../../guides/api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Upload a document for extraction](../../guides/documents/how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.
