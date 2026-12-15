---
title: "Revoke an API key"
description: "Permanently stop an API key, for example when it leaked or is no longer used."
sidebar_position: 204
---

:::note Required permissions

`integration.api_key.manage`

:::

## Steps

1. Open **Integration → API Keys** and find the key.
2. Open the row's **Actions** menu and choose **Revoke**.
3. In **Revoke API Key?**, click **Revoke Key**. The key stops working immediately, cannot be reactivated, and is deleted after 15 days.

   ![Revoke API Key? dialog warning that the key stops working immediately and is deleted after 15 days, with Revoke Key highlighted (3)](/static/img/scale-xtract/api/revoke-dialog.webp)

4. If a system still needs access, give it a new key with [Create an API key](./procedure-create-key.md).

## Related

**Rules**

- [API key rules](./constraint-key-rules.md)
