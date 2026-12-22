---
id: credential-stores
title: "Credential stores"
sidebar_label: "Credential stores"
sidebar_position: 17
description: "Add an external credential store such as HashiCorp Vault so that agents and assets read credentials from it instead of the Center database."
displayed_sidebar: cloudSidebar
---

# Credential stores

Agents and assets of the organizational unit can read their credentials from an external store, for example HashiCorp Vault, instead of the Center database. Until you add a store, agents and assets keep their credentials in the Center database.

## Before you start

- You need the Organization Unit Administrator or System Administrator role to use the Center administration tabs.
- Prepare the connection details of your store: its address, authentication token and the paths that hold the secrets.

## Add a credential store

1. In **Administration**, click the **Credential stores** tab ①.
2. Click **Add credential store** ②.

   ![Credential stores tab with the Add credential store button](/static/img/cloud/user-guide/3-17-credential-stores.webp)

3. Enter the following information:

   | Field | Description |
   | --- | --- |
   | Name ① (required) | The name of the store. |
   | Type ① (required) | The type of the store. The default is **HashiCorp Vault**. |
   | Vault URL ② (required) | The address of the store, for example `https://vault.example.com:8200`. |
   | Secrets engine ② | The secrets engine of the store. The default is **KV v2**. |
   | Authentication ③ (required) | The authentication method. The default is **Token**. |
   | Namespace ③ | Optional. |
   | Token ③ (required) | The token that Center uses to connect to the store. |
   | Paths of agent credentials ④ | The paths of the agent credentials. Type one path per line, for example `/secret/agents`. |
   | Paths of assets ④ | The paths of the assets. Type one path per line, for example `/secret/assets`. |
   | Username key ⑤ | The key that holds the user name in a secret. The default is `username`. |
   | Password key ⑤ | The key that holds the password in a secret. The default is `password`. |
   | Cache (seconds) ⑤ | The cache time in seconds. The default is `60`. |

   When you choose a secret for an agent or an asset, the choice starts from these paths.

4. Click **Test connection** ⑥ to check the connection to the store.
5. Click **Save** ⑦.

   ![Add credential store dialog: connection fields, paths, keys, Test connection and Save](/static/img/cloud/user-guide/3-17-add-credential-store.webp)

The credential store list shows the **Name**, **Type**, **Address**, **Default for agents**, **Default for assets** and **Used by** of each store.

## Related topics

- [Assets](./assets.md)
- [Machines](./machines.md)
