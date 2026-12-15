---
title: "Change or disable an API key"
description: "Rename an API key, limit it to certain pipelines, set an expiry, or turn it off temporarily."
id: manage-key
sidebar_label: "Change or disable an API key"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change or disable an API key

**When to use:**

- User wants to restrict which pipelines a key can use
- User wants to pause a key without revoking it

Editing keeps the same key value. Only its settings change.

## Ways to do this

- [Edit or deactivate an API key](how-to/edit-key.md) — Rename an API key, change its pipeline scope or expiry, or switch it between Active and Deactive.

## Before you start

- **[API key rules](../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

[Edit or deactivate an API key](how-to/edit-key.md)

1. Open **Integration → API Keys** and find the key (**Search by Key name...**).
2. Open the row's **Actions** menu and choose **Edit**.

   ![API Keys list with the row's Actions menu open and Edit highlighted (2); the key value is masked](/static/img/scale-xtract/api/key-menu-edit.webp)

3. In **Edit API Key**, change **Key Name**, **Status** (Active or Deactive), **Pipeline Scope** or **Expires At**.

   ![Edit API Key dialog with Key Name, Status, Pipeline Scope and Expires At highlighted (3) and Save Changes highlighted (4)](/static/img/scale-xtract/api/edit-key-dialog.webp)

4. Click **Save Changes**. The toast "API key updated." appears.

Deactive keys stop working until you set them to Active again.
