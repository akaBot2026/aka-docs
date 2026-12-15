---
title: "Public API limits"
description: "The API allows about 120 requests per minute per key, uploads up to 25 MB and 20 pages, file names up to 255 characters and metadata up to 16 KB."
id: request-limits
sidebar_label: "Public API limits"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Public API limits

**Requirement level:** Required

- Rate limit: 120 requests per 60 seconds per API key by default. Back off and retry when you get HTTP 429.
- Uploads: up to 25 MB per file (HTTP 413 above), supported types as in [Document upload rules](../documents/upload-rules.md) (HTTP 415 otherwise).
- Pages: up to 20 pages per document by default. GET jobs/upload-limits returns the current maxPages. Send pageCount with jobs/presigned-url to be refused up front (HTTP 400); otherwise a longer document fails during processing.
- originalName up to 255 characters, metadata up to 16 KB.
- An upload reservation from jobs/presigned-url expires if it is not confirmed within about 1 hour.
- The pipeline must be published (HTTP 409 otherwise) and the quota active (HTTP 403 otherwise).

## Used in these guides

- [Extract a document through the API](../../guides/api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Poll for a job result](../../guides/api/how-to/poll-result.md) — Call the job result endpoint until the extraction is finished.
