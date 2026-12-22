---
title: "Credential rules"
description: "Credential names must be unique, the type cannot be changed after creation, and system-managed credentials are read-only."
id: rules
sidebar_label: "Credential rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Credential rules

Credential names must be unique, the type cannot be changed after creation, and system-managed credentials are read-only.

**Requirement level:** Required

- **Name** and **Credential Type** are required. If either is missing, the form shows "Name is required" / "Type is required".
- The credential ID is generated from the name, so the name must be unique. A duplicate name shows
  "Credential with name … already exists".
- When editing, the **Credential Type** cannot be changed.
- A credential whose **Managed** column is "Yes" is managed by the system: it only opens in **View Credential** mode
  and cannot be edited or deleted ("Managed credentials cannot be modified via API.").
- Deleting a credential cannot be undone.

## Used in these guides

- [Create a credential](../../guides/credential/create.md) — Create a credential (for example an API key) in Studio so the system can connect to an external service.
