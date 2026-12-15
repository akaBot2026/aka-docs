---
title: "API key rules"
description: "API keys are shown only once, act with their creator's permissions, can be limited to pipelines and an expiry date, and revoked keys cannot be restored."
sidebar_position: 400
---

- The full key is shown only once, right after creation ("Copy This Key Now"). It cannot be retrieved later. Create a new key if it is lost.
- Key Name is required, up to 100 characters.
- A key can do only what its creator's role allows (for example submitting and reading jobs, retrying, cancelling, reading quota, managing pipelines). If the creator loses the "Manage API keys" permission, the key is revoked automatically.
- **Pipeline Scope**: Full access works on every pipeline. Specific pipelines limits the key to the selected ones.
- **Expires At (Optional)**: after this time the key stops working (status Expired).
- Only Active keys work. Deactive turns a key off temporarily. Revoke stops it permanently and it is deleted after 15 days.
- Keys marked "Legacy Key - Rotate Recommended" should be replaced with a new key.
