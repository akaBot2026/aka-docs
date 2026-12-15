---
title: "Revoke an API key"
description: "Permanently stop an API key, for example when it leaked or is no longer used."
id: revoke-key
sidebar_label: "Revoke an API key"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Revoke an API key

**Required permissions:** `integration.api_key.manage`

## Before you start

- **[API key rules](../../../reference/api/key-rules.md)**\
  API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored.

## Steps

1. Open **Integration → API Keys** and find the key.
2. Open the row's **Actions** menu and choose **Revoke**.
3. In **Revoke API Key?**, click **Revoke Key**. The key stops working immediately, cannot be reactivated, and is deleted after 15 days.

   ![Revoke API Key? dialog warning that the key stops working immediately and is deleted after 15 days, with Revoke Key highlighted (3)](/static/img/scale-xtract/api/revoke-dialog.webp)

4. If a system still needs access, give it a new key with [Create an API key](create-key.md).

## Used in these guides

- [Revoke a leaked or unused API key](../revoke-key.md) — Permanently stop an API key that leaked or is no longer used.
