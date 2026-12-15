---
title: "Role rules"
description: "System roles cannot be changed or deleted, role names cannot be renamed, and you can grant only permissions you have yourself."
id: role-rules
sidebar_label: "Role rules"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Role rules

**Requirement level:** Required

- Built-in roles (**Administrator**, **Supervisor**, and **Member**) cannot be edited or deleted. **Administrator** has full workspace access and is separate from ScaleX company ownership.
- "Role name cannot be changed after creation." Role names must be unique.
- You can grant only permissions that you hold yourself.
- Some permissions depend on others. Selecting a manage permission adds its view permission automatically ("Automatically added: …"), and removing a view permission removes the manage permissions that need it.

## Used in these guides

- [Create a role](../../guides/roles/how-to/create.md) — Create a custom role with a name, description and the permissions it grants.
- [Edit a custom role](../../guides/roles/how-to/edit.md) — Change a custom role's description or permissions, or delete it.
