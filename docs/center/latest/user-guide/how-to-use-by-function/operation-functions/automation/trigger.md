---
id: trigger
title: "Trigger"
sidebar_label: "Trigger"
sidebar_position: 5
description: "Trigger documentation."
displayed_sidebar: centerSidebar
---
# Trigger

:::info Version Note
This page describes **Trigger** for akaBot Center versions **prior to v5.0.0.4**.  
If you are using **akaBot Center v5.0.0.4 or later** (multi-value conditions, active schedule search, Agent Pool triggers, and improved timeout/email handling), see [Trigger (v5.0.0.4+)](./trigger-v5.md).
:::

Trigger can help you to run Bot automatically with some conditions/

S1: Click in **Create New**button at the top right corner of the **Trigger**page to create a new trigger.

![image-20230528123104-2.png](/static/img/e28d03_image-20230528123104-2.png)

If you already have a **Trigger**, you can clic the 3 dots buttin at the trigger you want, click **Edit** button to update trigger as your wish.

![image-20230528123209-3.png](/static/img/163bf9_image-20230528123209-3.png)

S2: A form will appear for you to fill in. After fulfillment, please click **Save** to save your work.

![image-20230528123953-1.png](/static/img/69c064_image-20230528123953-1.png)

|  |  |
| --- | --- |
| **Field** | **Description** |
| Name | Enter the name of trigger |
| Component | Choose option in the dropdown list |
| Condition (click in “plus” button to add, or “Trash bin icon” button to delete) | |
| When | Choose in the dropdown list:  <br/>- State: Status of task  <br/>- Agent  <br/>- Workflow  <br/>Then choose a value in the “Equal box” dropdown list |
| And | Choose in the dropdown list:  <br/>- State: Status of task  <br/>- Agent  <br/>- Workflow  <br/>Then choose a value in the “Equal box” dropdown list |
| Activities (click in “plus” button to add, or “Trash bin icon” button to delete) | |
| Then | Choose in the dropdown list:  <br/>- Send Mail  <br/>- Start Task  <br/>- Stop Task  <br/>- Delete Task  <br/>- Start Process  <br/>- Stop Specific Task  <br/>- Retry  <br/>- Schedule |
| And | Choose in the dropdown list:  <br/>- Send Mail  <br/>- Start Task  <br/>- Stop Task  <br/>- Start Process  <br/>- Stop Specific Task  <br/>- Delete Task  <br/>- Retry  <br/>- Schedule |
