---
title: "API key rules"
description: "An API key is shown only once when it is created; at least one scope is required; revoking and deleting cannot be undone."
id: api-key
sidebar_label: "API key rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# API key rules

An API key is shown only once when it is created; at least one scope is required; revoking and deleting cannot be undone.

**Requirement level:** Required

- "Important: This is the only time you'll be able to see your API key." Copy and store the key right away.
- At least one **Scope** is required ("At least one scope is required"). A scope is a resource plus a permission (Read,
  Write, All). Adding a duplicate scope shows "This scope is already added".
- **Display Name** is at most 500 characters.
- **Revoke** disables the key immediately and it cannot be reactivated. **Delete** also removes access immediately.

## Used in these guides

- [Create an API key](../../guides/integration/create-api-key.md) — Create a scoped API key for an external system to call the platform's API.
