---
title: "Integrate via API"
description: "Integrate by calling the public REST API yourself, or let an AI coding assistant do it with the downloadable AI Integration Skill."
id: integrate
sidebar_label: "Integrate via API"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Integrate via API

Integrate by calling the public REST API yourself, or let an AI coding assistant do it with the downloadable AI Integration Skill.

**When to use:**

- User wants their ERP or app to send documents to Intelligent Document Processing Agent automatically
- Developer needs the steps and endpoints to call the Intelligent Document Processing Agent API

**On this page:**

- [Extract a document through the API](#extract-a-document-through-the-api)
- [Poll for the result](#poll-for-the-result)
- [Use an AI skill](#use-an-ai-skill)

## Extract a document through the API

### Before you start

- **[Document upload rules](../documents/extract.md#upload-rules)** — Uploads must be a supported file type, non-empty, at most 25 MB and 20 pages, with a file name up to 255 characters.
- **[Extraction quota](../quota/check-usage.md#extraction-quota)** — Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps.
- **[An active API key exists](./create-key.md#result)** — You have an API key with status Active whose full value is stored in the calling system.
- **[Pipeline has a published version](../pipeline/create.md#result)** — The pipeline has at least one published version, so documents can be uploaded to it.
- **[Quota is active](../quota/check-usage.md#check-quota-is-active)** — The company's plan is in force, not expired, and has pages and data storage left.

### Steps

1. Send the header x-api-key with every call to the Intelligent Document Processing Agent API (base URL on **Integration → Documentation**).
2. Optionally call GET jobs/pipelines to find the pipelineId.
3. Call POST jobs/presigned-url with originalName, mimeType and sizeBytes, and pageCount when you know it (GET jobs/upload-limits gives the page limit). Keep reference.fileId, policy.url and policy.fields from the answer.
4. Upload the file with a multipart POST to policy.url: send every field from policy.fields exactly as returned and put the file field last. Do not send x-api-key to this storage URL. Success is HTTP 204.
5. Call POST jobs/upload-success with fileId and pipelineId (optionally pipelineVersionId and metadata). The answer (HTTP 202) contains the jobId. Calling it again for the same file returns the same job.
6. How should your system receive the result?  
   - Your system can expose an HTTPS endpoint to receive callbacks: [Configure the pipeline webhook](../webhooks/receive-results.md)
   - Your system cannot receive incoming calls: [Poll for a job result](#poll-for-the-result)

### Troubleshooting

- 401 or 403: check that the key is Active, includes the pipeline in its scope, and that its creator has the needed permissions. See [API key rules](./overview.md#api-key-rules).
- 403 with a QUOTA_ code (for example QUOTA_STORAGE_EXCEEDED or QUOTA_LICENSE_INACTIVE): see [Extraction quota](../quota/check-usage.md#extraction-quota).
- 400 on presigned-url with "the limit is N": the document has more pages than allowed. Split it.
- 409 on upload-success: publish the pipeline first.
- 413 or 415: the file is too large or of an unsupported type.
- 429: slow down. See [Public API limits](#public-api-limits).

## Poll for the result

### Steps

1. Call `GET jobs/{jobId}/result` with the x-api-key header.
2. While it answers HTTP 202, the job is still processing. Wait and call again, increasing the wait (for example 2, 4, 8 seconds, then every 30 seconds).
3. When it answers HTTP 200, read the result.
4. Signatures and seals in the result are listed in signatures.items with an id, without the image. When you need an image, call `GET jobs/{jobId}/signatures/{signatureId}/url` for a short-lived URL, and call it again after the URL expires.

The live status stream (`jobs/{jobId}/events`) is for the app only and does not accept API keys. Poll the result or use a webhook.

## Use an AI skill

**Required permissions:** `integration.api_key.manage`

### Before you start

- **[An active API key exists](./create-key.md#result)** — You have an API key with status Active whose full value is stored in the calling system.

### Steps

1. Open **Integration → Documentation** and select the **Skills** tab.  ![Documentation page, Skills tab: (1) Skills tab, (2) Download SKILL.md button next to Copy Skill, with the How to Use steps below](/static/img/scale-xtract/api/skills-tab.webp)
2. In **AI Integration Skill**, click **Download SKILL.md** (or **Copy Skill**).
3. Add the skill to your AI tool as shown under **How to Use** (for example Claude Code, Cursor or Copilot).
4. Configure the base URL and your API key as environment variables in your project.
5. Ask your AI assistant to integrate Intelligent Document Processing Agent, for example to upload documents, start a job on your pipeline and receive results by webhook.

Download the skill from the same environment (dev, staging or production) you integrate with, and download it again when the API changes.

## Public REST API

Authenticate every call with the header x-api-key. Paths are relative to the API base URL shown on **Integration → Documentation**.

Main endpoints (each path follows `/api/v1/` on the base URL):

- Ingestion: GET jobs/upload-limits (page limit for one document), POST jobs/presigned-url (create upload URL), then a direct multipart POST of the file to storage, then POST jobs/upload-success (confirm upload and start job). `DELETE jobs/uploads/{fileId}` aborts an upload that was not submitted.
- Jobs: GET jobs, `GET jobs/{jobId}`, `GET jobs/{jobId}/result`, `GET jobs/{jobId}/file-url`, `GET jobs/{jobId}/signatures/{signatureId}/url` (short-lived URL of a signature or seal image), `POST jobs/{jobId}/retry`, `POST jobs/{jobId}/cancel`.
- Pipelines: GET jobs/pipelines, POST jobs/pipelines, `PUT jobs/pipelines/{pipelineId}`, `DELETE jobs/pipelines/{pipelineId}`, `GET jobs/pipeline/{pipelineId}/documents`, GET and `PUT jobs/pipelines/{pipelineId}/webhook`.

The Documentation page's **Manual** tab is an interactive API reference: the endpoint list by group (Introduction, Ingestion, Jobs, Pipelines, Models), request and response schemas, code samples in several languages, the server URL, and **Download OpenAPI Document**.

![Documentation page, Manual tab: API reference with the endpoint sidebar (Introduction, Ingestion, Jobs, Pipelines, Models) and search on the left, and the Intelligent Document Processing Agent API overview with Download OpenAPI Document, Authentication, Submit a document and Errors on the right](/static/img/scale-xtract/api/manual-tab.webp)

## Public API limits

- Rate limit: 120 requests per 60 seconds per API key by default. Back off and retry when you get HTTP 429.
- Uploads: up to 25 MB per file (HTTP 413 above), supported types as in [Document upload rules](../documents/extract.md#upload-rules) (HTTP 415 otherwise).
- Pages: up to 20 pages per document by default. GET jobs/upload-limits returns the current maxPages. Send pageCount with jobs/presigned-url to be refused up front (HTTP 400); otherwise a longer document fails during processing.
- originalName up to 255 characters, metadata up to 16 KB.
- An upload reservation from jobs/presigned-url expires if it is not confirmed within about 1 hour.
- The pipeline must be published (HTTP 409 otherwise) and the quota active (HTTP 403 otherwise).
