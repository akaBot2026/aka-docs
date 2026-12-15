---
title: "Create an API key"
description: "Create an API key for an external system, choose its pipeline scope and expiry, and copy it once."
sidebar_position: 200
---

:::note Required permissions

`integration.api_key.manage`

:::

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

## Related

**Rules**

- [API key rules](./constraint-key-rules.md)

**Result**

- [An active API key exists](./state-key-active.md)
