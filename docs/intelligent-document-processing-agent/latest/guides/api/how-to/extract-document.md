---
title: "Extract a document through the API"
description: "Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling."
id: extract-document
sidebar_label: "Extract a document through the API"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Extract a document through the API

## Before you start

- **[Public API limits](../../../reference/api/request-limits.md)**\
  The API allows about 120 requests per minute per key, uploads up to 25 MB and 20 pages, file names up to 255 characters and metadata up to 16 KB.
- **[Document upload rules](../../../reference/documents/upload-rules.md)**\
  Uploads must be a supported file type, non-empty, at most 25 MB and 20 pages, with a file name up to 255 characters.
- **[Extraction quota](../../../reference/quota/extraction-quota.md)**\
  Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.

## Steps

1. Send the header x-api-key with every call to the Intelligent Document Processing Agent API (base URL on **Integration → Documentation**).
2. Optionally call GET jobs/pipelines to find the pipelineId.
3. Call POST jobs/presigned-url with originalName, mimeType and sizeBytes, and pageCount when you know it (GET jobs/upload-limits gives the page limit). Keep reference.fileId, policy.url and policy.fields from the answer.
4. Upload the file with a multipart POST to policy.url: send every field from policy.fields exactly as returned and put the file field last. Do not send x-api-key to this storage URL. Success is HTTP 204.
5. Call POST jobs/upload-success with fileId and pipelineId (optionally pipelineVersionId and metadata). The answer (HTTP 202) contains the jobId. Calling it again for the same file returns the same job.
6. How should your system receive the result?

   - Your system can expose an HTTPS endpoint to receive callbacks: [Configure the pipeline webhook](../../webhooks/how-to/configure.md)
   - Your system cannot receive incoming calls: [Poll for a job result](poll-result.md)

## Troubleshooting

- 401 or 403: check that the key is Active, includes the pipeline in its scope, and that its creator has the needed permissions. See [API key rules](../../../reference/api/key-rules.md).
- 403 with a QUOTA_ code (for example QUOTA_STORAGE_EXCEEDED or QUOTA_LICENSE_INACTIVE): see [Extraction quota](../../../reference/quota/extraction-quota.md).
- 400 on presigned-url with "the limit is N": the document has more pages than allowed. Split it.
- 409 on upload-success: publish the pipeline first.
- 413 or 415: the file is too large or of an unsupported type.
- 429: slow down. See [Public API limits](../../../reference/api/request-limits.md).

## Prerequisites to check

- [An active API key exists](../../../troubleshooting/api/key-active.md) — You have an API key with status Active whose full value is stored in the calling system.
- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it.
- [Quota is active](../../../troubleshooting/quota/active.md) — The company's plan is in force, not expired, and has pages and data storage left.

## Features used

- [Public REST API](../features/public-api.md) — Lets external systems upload documents, start extraction jobs, read results, manage pipelines and read quota with an API key.

## Used in these guides

- [Integrate Intelligent Document Processing Agent into my system via API](../integrate.md) — Connect another application to Intelligent Document Processing Agent to upload documents and receive extraction results automatically.
- [Extract data from a document](../../documents/extract.md) — Send a document to a pipeline so Intelligent Document Processing Agent extracts its data, from the web app or through the API.
