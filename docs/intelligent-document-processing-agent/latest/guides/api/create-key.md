---
title: "Get an API key"
description: "Create an API key so an external system can call the Intelligent Document Processing Agent API."
id: create-key
sidebar_label: "Get an API key"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Get an API key

**When to use:**

- User needs credentials for another system to call Intelligent Document Processing Agent
- User lost an API key and needs a new one

API keys authenticate external systems. They are shown only once when created.

## Ways to do this

- [Create an API key](how-to/create-key.md) — Create an API key for an external system, choose its pipeline scope and expiry, and copy it once.

## Before you start

- **[API key rules](../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

[Create an API key](how-to/create-key.md)

1. Open **Integration → API Keys** and click **Create API Key**.
2. Enter a **Key Name** that identifies the system (for example "ERP Production").

   ![Create API Key dialog: (2) Key Name, (3) Status, (4) Pipeline Scope Full access option, (5) Expires At (Optional), (6) Create API Key button](/static/img/scale-xtract/api/create-key-dialog.webp)

3. Leave **Status** as Active.
4. Under **Pipeline Scope**, choose **Full access**, or **Specific pipelines** and pick them in **Select pipelines...**.
5. Optionally set **Expires At (Optional)**. Leave it blank for no expiration.
6. Click **Create API Key**.
7. In **API Key Created**, copy the key and store it in the external system's secret settings. It is shown only once.
8. Click **I Have Copied the Key**.
