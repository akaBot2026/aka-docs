---
title: "Pipeline has a published version"
description: "The pipeline has at least one published version, so documents can be uploaded to it."
sidebar_position: 501
---

Uploads to a pipeline without a published version are blocked: the Documents page shows "Publish this Pipeline before uploading Documents.", and the API rejects the job with HTTP 409.

## How to Check

Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.

## Related

**Reached by**

- [Generate a pipeline from sample documents](./procedure-create-with-ai.md)
- [Create a pipeline with the wizard](./procedure-create-manual.md)
- [Create, edit and publish a new version](./procedure-update-version.md)
