---
title: "Create a custom role"
description: "Define a new role with exactly the permissions a group of users needs."
id: create
sidebar_label: "Create a custom role"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Create a custom role

**When to use:**

- The built-in roles give too much or too little access

Custom roles combine permissions per module, such as reviewing documents or managing pipelines.

## Ways to do this

- [Create a role](how-to/create.md) — Create a custom role with a name, description and the permissions it grants.

## Before you start

- **[Role rules](../../reference/roles/role-rules.md)**\
  System roles cannot be changed or deleted, role names cannot be renamed, and you can grant only permissions you have yourself.

## Steps

[Create a role](how-to/create.md)

1. Open **Settings → Roles & Permissions** and click **Create new role**.

   ![Roles & Permissions page with role cards and the Create new role button highlighted](/static/img/scale-xtract/roles/roles-page.webp)

2. On **Role details**, enter the **Role name** (it cannot be changed later) and a **Description**.

   ![Create new role dialog: (2) Role name with Description below, (3) Copy permissions from role, (4) Continue button](/static/img/scale-xtract/roles/create-role-dialog.webp)

3. Optionally choose a role in **Copy permissions from role** to start from its permissions.
4. Click **Continue**.
5. On **Add permissions**, tick the permissions for each module (Documents, Processing, Human Review, Jobs, Webhooks, API Keys, ScaleConnect, Pipelines, Memory Groups, AI Models, Workspace), or use **Select all**.
6. Click **Create role**. The toast "Role created successfully" appears.
7. Give the role to users with [Change a user's roles](../users/how-to/assign-role.md).
