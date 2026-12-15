---
title: "Pipeline has a published version"
description: "The pipeline has at least one published version, so documents can be uploaded to it."
id: published
sidebar_label: "Pipeline has a published version"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Pipeline has a published version

**Check:** Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.

Uploads to a pipeline without a published version are blocked: the Documents page shows "Publish this Pipeline before uploading Documents.", and the API rejects the job with HTTP 409.

## How to resolve

- [Generate a pipeline from sample documents](../../guides/pipeline/how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
- [Create a pipeline with the wizard](../../guides/pipeline/how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
- [Create, edit and publish a new version](../../guides/pipeline/how-to/update-version.md) — Create a draft from a published version, change its configuration, and publish it as a new version.

## Used in these guides

- [Extract a document through the API](../../guides/api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Upload a document for extraction](../../guides/documents/how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.
- [Clone a pipeline](../../guides/pipeline/how-to/clone.md) — Create a new pipeline whose Draft v1 copies the latest published version of an existing pipeline.
- [Connect a ScaleConnect connector](../../guides/scaleconnect/how-to/connect.md) — Link a ScaleConnect connector such as Gmail or a CRM to a pipeline so its documents are processed automatically.
