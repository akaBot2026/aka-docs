---
title: "Poll for a job result"
description: "Call the job result endpoint until the extraction is finished."
id: poll-result
sidebar_label: "Poll for a job result"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Poll for a job result

## Before you start

- **[Public API limits](../../../reference/api/request-limits.md)**\
  The API allows about 120 requests per minute per key, uploads up to 25 MB and 20 pages, file names up to 255 characters and metadata up to 16 KB.

## Steps

1. Call `GET jobs/{jobId}/result` with the x-api-key header.
2. While it answers HTTP 202, the job is still processing. Wait and call again, increasing the wait (for example 2, 4, 8 seconds, then every 30 seconds).
3. When it answers HTTP 200, read the result.
4. Signatures and seals in the result are listed in signatures.items with an id, without the image. When you need an image, call `GET jobs/{jobId}/signatures/{signatureId}/url` for a short-lived URL, and call it again after the URL expires.

The live status stream (`jobs/{jobId}/events`) is for the app only and does not accept API keys. Poll the result or use a webhook.

## Features used

- [Public REST API](../features/public-api.md) — Lets external systems upload documents, start extraction jobs, read results, manage pipelines and read quota with an API key.

## Used in these guides

- [Extract a document through the API](extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
