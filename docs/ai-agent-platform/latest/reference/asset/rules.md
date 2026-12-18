---
title: "Asset rules"
description: "Assets created in the UI always have global scope; the name and type cannot be changed after creation."
id: rules
sidebar_label: "Asset rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Asset rules

Assets created in the UI always have global scope; the name and type cannot be changed after creation.

**Requirement level:** Required

- **Name** is required, 1 to 255 characters. **Value** is required. **Create** is disabled while the form is invalid.
- **Type** is one of String, Number, Boolean, Secret, Object. The **Value** field changes with the type: Boolean offers
  **True**/**False**, Secret is a password field, Object is a JSON editor.
- The create dialog has no scope field: new assets always have global scope and every agent can use them. The
  **Scope:** filter on the list is only for viewing assets by agent.
- When editing, **Name** and **Type** are locked. To change them, delete the asset and create it again.
- Secret values are shown as `••••••••` in the list.

## Used in these guides

- [Create an Asset](../../guides/asset/create.md) — Store a shared value (string, number, true/false, secret, JSON) for agents and workflows to read when they run.
- [Edit an Asset value](../../guides/asset/edit.md) — Change the description, tags or value of an existing asset.
