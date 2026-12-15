---
title: "API key rules"
description: "API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored."
id: key-rules
sidebar_label: "API key rules"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# API key rules

**Requirement level:** Required

- The full key is shown only once, right after creation ("Copy This Key Now"). It cannot be retrieved later. Create a new key if it is lost.
- Key Name is required, up to 100 characters.
- A key can do only what its creator's role allows (for example submitting and reading jobs, retrying, cancelling, reading quota, managing pipelines). If the creator loses the "Manage API keys" permission, the key is revoked automatically.
- **Pipeline Scope**: Full access works on every pipeline. Specific pipelines limits the key to the selected ones.
- **Expires At (Optional)**: after this time the key stops working (status Expired).
- Only Active keys work. Deactive turns a key off temporarily. Revoke stops it permanently and it is deleted after 15 days.
- Keys marked "Legacy Key - Rotate Recommended" should be replaced with a new key.

## Used in these guides

- [Create an API key](../../guides/api/how-to/create-key.md) — Create an API key for an external system, choose its pipeline scope and expiry, and copy it once.
- [Edit or deactivate an API key](../../guides/api/how-to/edit-key.md) — Rename an API key, change its pipeline scope or expiry, or switch it between Active and Deactive.
- [Extract a document through the API](../../guides/api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Revoke an API key](../../guides/api/how-to/revoke-key.md) — Permanently stop an API key, for example when it leaked or is no longer used.
- [Delete a pipeline through the API](../../guides/pipeline/how-to/delete-via-api.md) — Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline.
