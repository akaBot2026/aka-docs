---
title: "API"
description: "Create and manage API keys, then send documents and read results from your own system."
id: overview
sidebar_label: "API"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# API

Create and manage API keys, then send documents and read results from your own system.

## Pages in this section

- [Create an API key](./create-key.md) — API keys authenticate external systems. They are shown only once when created.
- [Edit an API key](./manage-key.md) — Editing keeps the same key value. Only its settings change.
- [Revoke an API key](./revoke-key.md) — Revoked keys stop working immediately and cannot be restored.
- [Integrate via API](./integrate.md) — Integrate by calling the public REST API yourself, or let an AI coding assistant do it with the downloadable AI Integration Skill.

## API key rules

- The full key is shown only once, right after creation ("Copy This Key Now"). It cannot be retrieved later. Create a new key if it is lost.
- Key Name is required, up to 100 characters.
- A key can do only what its creator's role allows (for example submitting and reading jobs, retrying, cancelling, reading quota, managing pipelines). If the creator loses the "Manage API keys" permission, the key is revoked automatically.
- **Pipeline Scope**: Full access works on every pipeline. Specific pipelines limits the key to the selected ones.
- **Expires At (Optional)**: after this time the key stops working (status Expired).
- Only Active keys work. Deactive turns a key off temporarily. Revoke stops it permanently and it is deleted after 15 days.
- Keys marked "Legacy Key - Rotate Recommended" should be replaced with a new key.
