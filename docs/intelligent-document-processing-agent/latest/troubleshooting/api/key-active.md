---
title: "An active API key exists"
description: "You have an API key with status Active whose full value is stored in the calling system."
id: key-active
sidebar_label: "An active API key exists"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# An active API key exists

**Check:** Open Integration → API Keys and check that the key's Status is Active (not Deactive, Expired or Revoked), its Scope includes the pipeline, and you still have the full key value saved.

![API Keys table with the Active badge highlighted in the Status column; the key value is masked](/static/img/scale-xtract/api/key-active.webp)

The list shows only a masked key. If the full value was lost, create a new key.

## How to resolve

- [Create an API key](../../guides/api/how-to/create-key.md) — Create an API key for an external system, choose its pipeline scope and expiry, and copy it once.

## Used in these guides

- [Extract a document through the API](../../guides/api/how-to/extract-document.md) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
- [Integrate with the AI Integration Skill](../../guides/api/how-to/use-ai-skill.md) — Download the Intelligent Document Processing Agent API skill and let an AI coding assistant implement the integration in your project.
- [Delete a pipeline through the API](../../guides/pipeline/how-to/delete-via-api.md) — Permanently delete a pipeline and its versions using an API key with permission to manage that pipeline.
