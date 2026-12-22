---
title: "Create an API key"
description: "API keys authenticate external systems. They are shown only once when created."
id: create-key
sidebar_label: "Create an API key"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create an API key

API keys authenticate external systems. They are shown only once when created.

**When to use:**

- User needs credentials for another system to call Intelligent Document Processing Agent
- User lost an API key and needs a new one

## Before you start

- **[API key rules](./overview.md#api-key-rules)** — API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

1. Open **Integration → API Keys** and click **Create API Key**.
2. Enter a **Key Name** that identifies the system (for example "ERP Production").  ![Create API Key dialog: (2) Key Name, (3) Status, (4) Pipeline Scope Full access option, (5) Expires At (Optional), (6) Create API Key button](/static/img/scale-xtract/api/create-key-dialog.webp)
3. Leave **Status** as Active.
4. Under **Pipeline Scope**, choose **Full access**, or **Specific pipelines** and pick them in **Select pipelines...**.
5. Optionally set **Expires At (Optional)**. Leave it blank for no expiration.
6. Click **Create API Key**.
7. In **API Key Created**, copy the key and store it in the external system's secret settings. It is shown only once.
8. Click **I Have Copied the Key**.

## Result

**An active API key exists** — **Check:** Open Integration → API Keys and check that the key's Status is Active (not Deactive, Expired or Revoked), its Scope includes the pipeline, and you still have the full key value saved.

![API Keys table with the Active badge highlighted in the Status column; the key value is masked](/static/img/scale-xtract/api/key-active.webp)

The list shows only a masked key. If the full value was lost, create a new key.

## Related

- [Revoke an API key](./revoke-key.md) — Permanently stop an API key, for example when it leaked or is no longer used.
