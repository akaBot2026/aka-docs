---
title: "Upload a document for extraction"
description: "Upload a file to a published pipeline in the web app to start an extraction job."
id: upload
sidebar_label: "Upload a document for extraction"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Upload a document for extraction

**Required permissions:** `jobs.submit`

## Before you start

- **[Document upload rules](../../../reference/documents/upload-rules.md)**\
  Uploads must be a supported file type, non-empty, at most 25 MB and 20 pages, with a file name up to 255 characters.
- **[Extraction quota](../../../reference/quota/extraction-quota.md)**\
  Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.

## Steps

1. Open **Documents** in the sidebar (**All Pipelines**, or a pipeline under **Pipeline**).
2. Click **Upload Document**.
3. If you started from All Pipelines, choose the **Pipeline**. Only published pipelines are listed.

   ![Upload Document dialog: (3) Pipeline selector, (4) Document File upload area, (5) Upload Document button](/static/img/scale-xtract/documents/upload-dialog.webp)

4. Under **Document File**, click **Click to Select a Document...** and choose the file.
5. Click **Upload Document**. The toast "Document uploaded." appears and the document shows Processing.
6. Wait until the status changes to To Review (or Confirmed if auto-approved). Follow progress in **Monitoring → Jobs**.

## Troubleshooting

- Button disabled with "Publish this Pipeline before uploading Documents.": publish the pipeline first.
- Quota shortfall message: see [Extraction quota](../../../reference/quota/extraction-quota.md).
- Status Failed or Upload Failed: check the error in [Find a job and its status](../../jobs/how-to/find-job.md) and [Retry a failed job](../../jobs/how-to/retry.md).

## Prerequisites to check

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.
- [Quota is active](../../../troubleshooting/quota/active.md) — The company's plan is in force, not expired, and has pages and data storage left.

## Result

- [Document is waiting for review](../../../troubleshooting/documents/to-review.md) — Extraction finished and the document has status To Review.

## Used in these guides

- [Extract data from a document](../extract.md) — Send a document to a pipeline so Intelligent Document Processing Agent extracts its data, from the web app or through the API.
