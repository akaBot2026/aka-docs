---
title: "Create an API key"
description: "Create an API key for an external system, choose its pipeline scope and expiry, and copy it once."
id: create-key
sidebar_label: "Create an API key"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create an API key

**Required permissions:** `integration.api_key.manage`

## Before you start

- **[API key rules](../../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

1. Open **Integration → API Keys** and click **Create API Key**.
2. Enter a **Key Name** that identifies the system (for example "ERP Production").

   ![Create API Key dialog: (2) Key Name, (3) Status, (4) Pipeline Scope Full access option, (5) Expires At (Optional), (6) Create API Key button](/static/img/scale-xtract/api/create-key-dialog.webp)

3. Leave **Status** as Active.
4. Under **Pipeline Scope**, choose **Full access**, or **Specific pipelines** and pick them in **Select pipelines...**.
5. Optionally set **Expires At (Optional)**. Leave it blank for no expiration.
6. Click **Create API Key**.
7. In **API Key Created**, copy the key and store it in the external system's secret settings. It is shown only once.
8. Click **I Have Copied the Key**.

## Result

- [An active API key exists](../../../troubleshooting/api/key-active.md) — You have an API key with status Active whose full value is stored in the calling system.

## Used in these guides

- [Get an API key](../create-key.md) — Create an API key so an external system can call the Intelligent Document Processing Agent API.
- [Revoke an API key](revoke-key.md) — Permanently stop an API key, for example when it leaked or is no longer used.
