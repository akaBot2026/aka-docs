---
id: connections
title: "Connections"
sidebar_label: "Connections"
sidebar_position: 2
description: "Create connections to applications and view their status so that robots and triggers can use them."
displayed_sidebar: cloudSidebar
---

# Connections

A connection stores your sign-in to an application, so that robots and triggers can use it. You can create a connection from a connector or from the **Connections** page.

## Create a connection from a connector

1. Open the connector and click **Create Connection**.
2. Check the **Connection Name** ①.
3. In **Authentication** ②, select the method, for example **OAuth 2.0 Authorization Code**.
4. In **Scopes** ③, check the permissions that the connection requests. You cannot remove required scopes. To add more, type in the search box.
5. Click **Authorize with OAuth 2.0** ④ and sign in to the application.

   ![Create Connection page: connection name, authentication, scopes and Authorize with OAuth 2.0](/static/img/cloud/user-guide/5-2-create-connection.webp)

## View your connections

1. In the left menu of Integration Service, click **Connections**.
2. To find a connection, type in the search box or use the status and sharing filters ①.
3. To load the latest status, click **Refresh** ②.

   ![Connections page with search, status and sharing filters, Refresh and Add connection](/static/img/cloud/user-guide/5-2-connections.webp)

## Add a connection from the Connections page

1. On the **Connections** page, click **Add connection** ③.
2. In **Search connectors** ①, type the name of the connector.
3. Select the connector ②, for example **Gmail**.
4. Click **Create connection** ③. The setup opens in a new tab.

   ![Create connection dialog: search connectors, selected connector and Create connection](/static/img/cloud/user-guide/5-2-add-connection.webp)

## Related topics

- [Connectors](./connectors.md)
- [Triggers](./triggers.md)
