---
id: queues
title: "Queues"
sidebar_label: "Queues"
sidebar_position: 12
description: "Create queues, share them with sub-units and check the state of their items."
displayed_sidebar: cloudSidebar
---

# Queues

A queue is a container that holds work items, for example invoices, that machines process one by one. Queue items can store different types of data, such as customer details. New queues are empty. To add items to a queue, change their status and process them, use the queue activities in Akabot Studio.

## Find a queue

1. Click **Queue** in the left menu.
2. To narrow the list, type text in **Search** or select a value in the **Sharing** filter ①.

   ![Queue list: search, sharing filter, eye icon, more actions, sharing status and Create New](/static/img/cloud/user-guide/3-12-queues.webp)

The **Sharing** column ④ shows how the queue is shared, for example **Shared (2)** for a queue that is shared with two sub-units.

## Create a queue

1. In the **Queue** list, click **Create New** ⑤.
2. In **Create a new queue**, enter the following information. Fields that are marked with an asterisk are required.

   | Field | Description |
   | --- | --- |
   | **Name** ① | The name of the queue, for example **PO_Queue**. |
   | **Description** ② | A description of the queue, for example **Purchase orders to post in ERP**. |
   | **Unique Reference** ③ | Select it to enforce unique references in all transactions that are added to the queue. You cannot change this option after the queue is created. |
   | **Auto Retry** ③ | Select it to let Center retry to process an item when an application exception occurs. |
   | **JSON Schema** ④ | Optional. Add a JSON schema file in **Specific Data JSON Schema**, **Output Data JSON Schema** or **Analytics Data JSON Schema**. The schema describes the data of all transactions in the queue. The default file size limit is 256 KB. |

3. Click **Save** ⑤.

   ![Create a new queue dialog: name, description, options, JSON schemas and Save](/static/img/cloud/user-guide/3-12-create-queue.webp)

## View the details of a queue

1. In the **Queue** list, click the eye icon ② in the row of the queue.
2. Check the information on the details page.

   - The settings of the queue ①: name, description, **Unique Reference**, **Auto Retry** and creator.
   - The number of items in each state ②. **In Progress** is the number of items that are being processed. **Remaining** is the number of items that are not processed yet and have the status New. **Average Time** is the average time to process an item, in seconds. **Successful** is the number of transactions that are processed successfully. **App Exceptions** is the number of transactions that failed with an application exception. **Biz Exceptions** is the number of transactions that failed with a business exception.
   - The JSON schemas ③: **Specific Data**, **Output Data** and **Analytics Data**.
3. To see the items of the queue, scroll down to **Queue item** ④.

   ![Queue details page: settings, item counts, JSON schemas and Queue item list](/static/img/cloud/user-guide/3-12-queue-detail.webp)

## Edit or delete a queue

1. In the **Queue** list, click **⋯** ③ in the row of the queue.
2. Click **Edit** ① to change the queue, or click **Delete** ③ to delete it.

   ![Queue actions menu: Edit, Sharing and Delete](/static/img/cloud/user-guide/3-12-queue-menu.webp)

## Share a queue with sub-units

1. In the **Queue** list, click **⋯** in the row of the queue, and then click **Sharing** ②.
2. In **Sharing & Sub-Unit Assignment**, select how to share the queue.
   - **Public (All sub-units)** ①: the queue is available to all descendant sub-units.
   - **Private (Selected sub-units)** ②: the queue is available in this unit and in the sub-units that you select.
3. For **Private**, select the sub-units in **Assigned sub-units (optional)** ③.
4. Click **Save** ④.

   ![Sharing and Sub-Unit Assignment dialog: public or private, assigned sub-units and Save](/static/img/cloud/user-guide/3-12-queue-sharing.webp)

The **Sharing** column of the queue shows the new sharing status.

## Related topics

- [Triggers](./triggers.md)
- [Agent pools](./agent-pools.md)
