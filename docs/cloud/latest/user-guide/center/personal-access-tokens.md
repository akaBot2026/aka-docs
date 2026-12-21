---
id: personal-access-tokens
title: "Personal Access Tokens (PAT)"
sidebar_label: "Personal Access Tokens (PAT)"
sidebar_position: 19
description: "Create a Personal Access Token so that another system can call the Center API without an account and password."
displayed_sidebar: cloudSidebar
---

# Personal Access Tokens (PAT)

A Personal Access Token (PAT) lets another system call the Center API. You do not need to send an account and password to the third party.

## Before you start

- You need the Organization Unit Administrator or System Administrator role to use the Center administration tabs.

## Create a PAT

1. In **Administration**, click the **Personal Access Tokens (PAT)** tab ①.
2. Click **Create New** ②.

   ![Personal Access Tokens tab with the Create New button](/static/img/cloud/user-guide/3-19-pat.webp)

3. Enter the following information:

   | Field | Description |
   | --- | --- |
   | Alias Name ① (required) | A short alias, for example `sap-erp`. Use the name of the third party that receives the token. |
   | Name ② (required) | The name of the token, for example `SAP ERP integration`. |
   | Description ③ | Optional. A description of the token, for example `Pushes invoice items to Invoice_Queue`. |
   | Roles ④ (required) | The roles of the token. They decide what the token can do. |
   | Expire Date ⑤ (required) | The date when the token expires. |
   | Status ⑥ (required) | The status of the token. The default is **Active**. |

4. Click **Save** ⑦.

   ![Create Personal Access Token dialog: alias, name, description, roles, expire date, status and Save](/static/img/cloud/user-guide/3-19-create-pat.webp)

The PAT list shows the **Alias Name**, **Name**, **Token Prefix**, **Description**, **Roles** and **Status** of each token.

## Related topics

- [Center access and roles](./center-access-and-roles.md)
- [Webhooks](./webhooks.md)
