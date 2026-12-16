---
title: "Extract a document"
description: "Each uploaded document starts an extraction job on a published pipeline. Upload in the web app for occasional files, or use the API to automate it from another system."
id: extract
sidebar_label: "Extract a document"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Extract a document

Each uploaded document starts an extraction job on a published pipeline. Upload in the web app for occasional files, or use the API to automate it from another system.

**When to use:**

- User wants Intelligent Document Processing Agent to read the fields of an invoice, receipt, contract or other document
- User wants to upload a file and get structured data back

## Before you start

- **[Extraction quota](../quota/check-usage.md#extraction-quota)** — Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.
- **[Public API limits](../api/integrate.md#public-api-limits)** — The API allows about 120 requests per minute per key, uploads up to 25 MB and 20 pages, file names up to 255 characters and metadata up to 16 KB.
- **[Pipeline has a published version](../pipeline/create.md#result)** — The pipeline has at least one published version, so documents can be uploaded to it.
- **[Quota is active](../quota/check-usage.md#check-quota-is-active)** — The company's plan is in force, not expired, and has pages and data storage left.

## Steps

1. Open **Documents** in the sidebar (**All Pipelines**, or a pipeline under **Pipeline**).
2. Click **Upload Document**.
3. If you started from All Pipelines, choose the **Pipeline**. Only published pipelines are listed.  ![Upload Document dialog: (3) Pipeline selector, (4) Document File upload area, (5) Upload Document button](/static/img/scale-xtract/documents/upload-dialog.webp)
4. Under **Document File**, click **Click to Select a Document...** and choose the file.
5. Click **Upload Document**. The toast "Document uploaded." appears and the document shows Processing.
6. Wait until the status changes to To Review (or Confirmed if auto-approved). Follow progress in **Monitoring → Jobs**.

## Result

**Document is waiting for review** — **Check:** Open Documents (or the pipeline's documents) and check that the document's status is To Review.

![Documents table with the To Review badge highlighted for test-invoice.txt](/static/img/scale-xtract/documents/to-review-status.webp)

Documents end up here when the pipeline does not auto-approve them, for example when Auto-Approve Results is off or confidence is below the threshold. Auto-approved documents go straight to Confirmed.

## Troubleshooting

- Button disabled with "Publish this Pipeline before uploading Documents.": publish the pipeline first.
- Quota shortfall message: see [Extraction quota](../quota/check-usage.md#extraction-quota).
- Status Failed or Upload Failed: check the error in [Find a job and its status](../jobs/track.md) and [Retry a failed job](../jobs/retry.md).

## Upload rules

- Supported file types in the Upload Document dialog: PDF, PNG, JPG/JPEG, TIFF, TXT, DOCX and XML ("PDF, images, text, DOCX, or XML up to 25 MB").
- Maximum file size: 25 MB. Larger files are rejected (HTTP 413 in the API).
- A document can have at most 20 pages by default (set per deployment). For PDFs, the dialog counts the pages before upload: "This Document has N pages, more than the limit of 20 pages per Document. Choose a shorter Document or split it." The real page count is checked again during processing, and a longer document fails with "The document has N pages; the limit is 20".
- Empty files are rejected. File names can be at most 255 characters.
- The target pipeline must have a published version.
- For PDFs, the page count is checked against the remaining quota before upload: "This Document has N pages, but only M remain in your extraction quota. Choose a shorter Document or ask an administrator to extend the quota."

## Related

- [Integrate via API](../api/integrate.md) — Send documents from your own system instead of uploading them in the app.
