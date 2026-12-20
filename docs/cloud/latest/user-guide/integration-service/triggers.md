---
id: triggers
title: "Triggers"
sidebar_label: "Triggers"
sidebar_position: 3
description: "Create triggers that start an automation when an event happens in a connected application."
displayed_sidebar: cloudSidebar
---

# Triggers

A trigger starts an automation when an event happens in a connected application.

## Before you start

- Create a connection to the application first. See [Connections](./connections.md).

## View triggers

1. In the left menu of Integration Service, click **Triggers**.
2. To find a trigger, type in the search box or use the status filter ①.
3. To load the latest list, click **Refresh** ②.

   ![Triggers page with search, status filter, Refresh and Add trigger](/static/img/cloud/user-guide/5-3-is-triggers.webp)

## Create a trigger

1. On the **Triggers** page, click **Add trigger** ③.
2. Enter the following information:

   | Field | Description |
   | --- | --- |
   | **Connection** ① | The connection to the application. Required. |
   | **Event** ② | The event that starts the trigger, for example a new email. Required. |
   | **Trigger** ③ | The name of the trigger. Required. |
   | **Webhook Callback URL** ④ | An HTTPS URL that receives the event notifications. Optional. |

3. Click **Save** ⑤.

   ![Create Trigger dialog: connection, event, trigger name, webhook callback URL and Save](/static/img/cloud/user-guide/5-3-create-is-trigger.webp)

## Related topics

- [Connections](./connections.md)
- [Connectors](./connectors.md)
