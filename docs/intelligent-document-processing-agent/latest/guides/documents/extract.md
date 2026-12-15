---
title: "Extract data from a document"
description: "Send a document to a pipeline so Intelligent Document Processing Agent extracts its data, from the web app or through the API."
id: extract
sidebar_label: "Extract data from a document"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Extract data from a document

**When to use:**

- User wants Intelligent Document Processing Agent to read the fields of an invoice, receipt, contract or other document
- User wants to upload a file and get structured data back

Each uploaded document starts an extraction job on a published pipeline. Upload in the web app for occasional files, or use the API to automate it from another system.

## Ways to do this

- [Upload a document for extraction](how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.
- [Extract a document through the API](../api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.

## Used in these guides

- [Intelligent Document Processing Agent](../../overview.md) — AI document extraction: build pipelines that classify documents and extract structured data, review results, and deliver them to your systems by API or webhook.

## Before you start

- **[Document upload rules](../../reference/documents/upload-rules.md)**\
  Uploads must be a supported file type, non-empty, at most 25 MB and 20 pages, with a file name up to 255 characters.
- **[Extraction quota](../../reference/quota/extraction-quota.md)**\
  Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.
- **[Public API limits](../../reference/api/request-limits.md)**\
  The API allows about 120 requests per minute per key, uploads up to 25 MB and 20 pages, file names up to 255 characters and metadata up to 16 KB.

## Steps

### [Upload a document for extraction](how-to/upload.md)

1. Check that [Pipeline has a published version](../../troubleshooting/pipeline/published.md).
   Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.
   If this requirement is not met: follow [Generate a pipeline from sample documents](../pipeline/how-to/create-with-ai.md) or [Create a pipeline with the wizard](../pipeline/how-to/create-manual.md) or [Create, edit and publish a new version](../pipeline/how-to/update-version.md).
2. Check that [Quota is active](../../troubleshooting/quota/active.md).
   Open Settings → Plan & Usage. The status is Active, Expiring Soon or High Usage (not Limit Exceeded, Storage Full, Expired, No License or Not Configured), and Remaining is enough for the documents you plan to process.
   If this requirement is not met: follow [Get more extraction quota](../quota/how-to/request-extension.md).
3. [Upload a document for extraction](how-to/upload.md)
   1. Open **Documents** in the sidebar (**All Pipelines**, or a pipeline under **Pipeline**).
   2. Click **Upload Document**.
   3. If you started from All Pipelines, choose the **Pipeline**. Only published pipelines are listed.

      ![Upload Document dialog: (3) Pipeline selector, (4) Document File upload area, (5) Upload Document button](/static/img/scale-xtract/documents/upload-dialog.webp)

   4. Under **Document File**, click **Click to Select a Document...** and choose the file.
   5. Click **Upload Document**. The toast "Document uploaded." appears and the document shows Processing.
   6. Wait until the status changes to To Review (or Confirmed if auto-approved). Follow progress in **Monitoring → Jobs**.

### [Extract a document through the API](../api/how-to/extract-document.md)

1. Check that [An active API key exists](../../troubleshooting/api/key-active.md).
   Open Integration → API Keys and check that the key's Status is Active (not Deactive, Expired or Revoked), its Scope includes the pipeline, and you still have the full key value saved.
   If this requirement is not met: follow [Create an API key](../api/how-to/create-key.md).
2. Check that [Pipeline has a published version](../../troubleshooting/pipeline/published.md).
   Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.
   If this requirement is not met: follow [Generate a pipeline from sample documents](../pipeline/how-to/create-with-ai.md) or [Create a pipeline with the wizard](../pipeline/how-to/create-manual.md) or [Create, edit and publish a new version](../pipeline/how-to/update-version.md).
3. Check that [Quota is active](../../troubleshooting/quota/active.md).
   Open Settings → Plan & Usage. The status is Active, Expiring Soon or High Usage (not Limit Exceeded, Storage Full, Expired, No License or Not Configured), and Remaining is enough for the documents you plan to process.
   If this requirement is not met: follow [Get more extraction quota](../quota/how-to/request-extension.md).
4. [Extract a document through the API](../api/how-to/extract-document.md)
   1. Send the header x-api-key with every call to the Intelligent Document Processing Agent API (base URL on **Integration → Documentation**).
   2. Optionally call GET jobs/pipelines to find the pipelineId.
   3. Call POST jobs/presigned-url with originalName, mimeType and sizeBytes, and pageCount when you know it (GET jobs/upload-limits gives the page limit). Keep reference.fileId, policy.url and policy.fields from the answer.
   4. Upload the file with a multipart POST to policy.url: send every field from policy.fields exactly as returned and put the file field last. Do not send x-api-key to this storage URL. Success is HTTP 204.
   5. Call POST jobs/upload-success with fileId and pipelineId (optionally pipelineVersionId and metadata). The answer (HTTP 202) contains the jobId. Calling it again for the same file returns the same job.
   6. How should your system receive the result?

      - Your system can expose an HTTPS endpoint to receive callbacks: [Configure the pipeline webhook](../webhooks/how-to/configure.md)
      - Your system cannot receive incoming calls: [Poll for a job result](../api/how-to/poll-result.md)

## Troubleshooting

### [Upload a document for extraction](how-to/upload.md)

- Button disabled with "Publish this Pipeline before uploading Documents.": publish the pipeline first.
- Quota shortfall message: see [Extraction quota](../../reference/quota/extraction-quota.md).
- Status Failed or Upload Failed: check the error in [Find a job and its status](../jobs/how-to/find-job.md) and [Retry a failed job](../jobs/how-to/retry.md).

### [Extract a document through the API](../api/how-to/extract-document.md)

- 401 or 403: check that the key is Active, includes the pipeline in its scope, and that its creator has the needed permissions. See [API key rules](../../reference/api/key-rules.md).
- 403 with a QUOTA_ code (for example QUOTA_STORAGE_EXCEEDED or QUOTA_LICENSE_INACTIVE): see [Extraction quota](../../reference/quota/extraction-quota.md).
- 400 on presigned-url with "the limit is N": the document has more pages than allowed. Split it.
- 409 on upload-success: publish the pipeline first.
- 413 or 415: the file is too large or of an unsupported type.
- 429: slow down. See [Public API limits](../../reference/api/request-limits.md).
