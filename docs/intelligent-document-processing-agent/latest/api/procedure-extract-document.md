---
title: "Extract a document through the API"
description: "Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling."
sidebar_position: 202
---

## Before You Start

- [An active API key exists](./state-key-active.md)
- [Pipeline has a published version](../pipeline/state-published.md)
- [Quota is active](../quota/state-active.md)

## Steps

1. Send the header x-api-key with every call to the Intelligent Document Processing Agent API (base URL on **Integration → Documentation**).
2. Optionally call GET jobs/pipelines to find the pipelineId.
3. Call POST jobs/presigned-url with originalName, mimeType and sizeBytes, and pageCount when you know it (GET jobs/upload-limits gives the page limit). Keep reference.fileId, policy.url and policy.fields from the answer.
4. Upload the file with a multipart POST to policy.url: send every field from policy.fields exactly as returned and put the file field last. Do not send x-api-key to this storage URL. Success is HTTP 204.
5. Call POST jobs/upload-success with fileId and pipelineId (optionally pipelineVersionId and metadata). The answer (HTTP 202) contains the jobId. Calling it again for the same file returns the same job.
6. How should your system receive the result?

   - Your system can expose an HTTPS endpoint to receive callbacks: [Configure the pipeline webhook](../webhooks/procedure-configure.md)
   - Your system cannot receive incoming calls: [Poll for a job result](./procedure-poll-result.md)

## Failure handling

- 401 or 403: check that the key is Active, includes the pipeline in its scope, and that its creator has the needed permissions. See [API key rules](./constraint-key-rules.md).
- 403 with a QUOTA_ code (for example QUOTA_STORAGE_EXCEEDED or QUOTA_LICENSE_INACTIVE): see [Extraction quota](../quota/constraint-extraction-quota.md).
- 400 on presigned-url with "the limit is N": the document has more pages than allowed. Split it.
- 409 on upload-success: publish the pipeline first.
- 413 or 415: the file is too large or of an unsupported type.
- 429: slow down. See [Public API limits](./constraint-request-limits.md).

## Related

**Uses**

- [Public REST API](./capability-public-api.md)

**Rules**

- [Public API limits](./constraint-request-limits.md)
- [Document upload rules](../documents/constraint-upload-rules.md)
- [Extraction quota](../quota/constraint-extraction-quota.md)
