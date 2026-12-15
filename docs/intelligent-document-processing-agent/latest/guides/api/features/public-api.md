---
title: "Public REST API"
description: "Lets external systems upload documents, start extraction jobs, read results, manage pipelines and read quota with an API key."
id: public-api
sidebar_label: "Public REST API"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Public REST API

Authenticate every call with the header x-api-key. Paths are relative to the API base URL shown on **Integration → Documentation**.

Main endpoints (each path follows `/api/v1/` on the base URL):

- Ingestion: GET jobs/upload-limits (page limit for one document), POST jobs/presigned-url (create upload URL), then a direct multipart POST of the file to storage, then POST jobs/upload-success (confirm upload and start job). `DELETE jobs/uploads/{fileId}` aborts an upload that was not submitted.
- Jobs: GET jobs, `GET jobs/{jobId}`, `GET jobs/{jobId}/result`, `GET jobs/{jobId}/file-url`, `GET jobs/{jobId}/signatures/{signatureId}/url` (short-lived URL of a signature or seal image), `POST jobs/{jobId}/retry`, `POST jobs/{jobId}/cancel`.
- Pipelines: GET jobs/pipelines, POST jobs/pipelines, `PUT jobs/pipelines/{pipelineId}`, `DELETE jobs/pipelines/{pipelineId}`, `GET jobs/pipeline/{pipelineId}/documents`, GET and `PUT jobs/pipelines/{pipelineId}/webhook`.

The Documentation page's **Manual** tab is an interactive API reference: the endpoint list by group (Introduction, Ingestion, Jobs, Pipelines, Models), request and response schemas, code samples in several languages, the server URL, and **Download OpenAPI Document**.

![Documentation page, Manual tab: API reference with the endpoint sidebar (Introduction, Ingestion, Jobs, Pipelines, Models) and search on the left, and the Intelligent Document Processing Agent API overview with Download OpenAPI Document, Authentication, Submit a document and Errors on the right](/static/img/scale-xtract/api/manual-tab.webp)

## Available in these guides

- [Extract a document through the API](../how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Poll for a job result](../how-to/poll-result.md) — Call the job result endpoint until the extraction is finished.
- [Delete a pipeline through the API](../../pipeline/how-to/delete-via-api.md) — Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline.
