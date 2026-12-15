---
title: "Edit or deactivate an API key"
description: "Rename an API key, change its pipeline scope or expiry, or switch it between Active and Deactive."
sidebar_position: 201
---

:::note Required permissions

`integration.api_key.manage`

:::

## Steps

1. Open **Integration → API Keys** and find the key (**Search by Key name...**).
2. Open the row's **Actions** menu and choose **Edit**.

   ![API Keys list with the row's Actions menu open and Edit highlighted (2); the key value is masked](/static/img/scale-xtract/api/key-menu-edit.webp)

3. In **Edit API Key**, change **Key Name**, **Status** (Active or Deactive), **Pipeline Scope** or **Expires At**.

   ![Edit API Key dialog with Key Name, Status, Pipeline Scope and Expires At highlighted (3) and Save Changes highlighted (4)](/static/img/scale-xtract/api/edit-key-dialog.webp)

4. Click **Save Changes**. The toast "API key updated." appears.

Deactive keys stop working until you set them to Active again.

## Related

**Rules**

- [API key rules](./constraint-key-rules.md)
