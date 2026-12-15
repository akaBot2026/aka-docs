---
title: "Poll for a job result"
description: "Call the job result endpoint until the extraction is finished."
sidebar_position: 203
---

## Steps

1. Call `GET jobs/{jobId}/result` with the x-api-key header.
2. While it answers HTTP 202, the job is still processing. Wait and call again, increasing the wait (for example 2, 4, 8 seconds, then every 30 seconds).
3. When it answers HTTP 200, read the result.
4. Signatures and seals in the result are listed in signatures.items with an id, without the image. When you need an image, call `GET jobs/{jobId}/signatures/{signatureId}/url` for a short-lived URL, and call it again after the URL expires.

The live status stream (`jobs/{jobId}/events`) is for the app only and does not accept API keys. Poll the result or use a webhook.

## Related

**Uses**

- [Public REST API](./capability-public-api.md)

**Rules**

- [Public API limits](./constraint-request-limits.md)
