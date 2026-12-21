---
id: audit-logs
title: "Audit logs"
sidebar_label: "Audit logs"
sidebar_position: 10
description: "Search, filter, export and read the audit log of changes in administration, licenses and sign-ins."
displayed_sidebar: cloudSidebar
---

# Audit logs

Audit logs show changes in Suite administration, licenses and sign-ins. Use them to see what happened, who did it and when.

## Find audit events

1. In **Administration**, click **Audit logs**.
2. Use the filters ① to narrow the list:
   - **Search**: type text to search the events.
   - **Source**, **Category** and **Status**: select a value in each list.
3. In the date range ②, select the dates in **From** and **To**.
4. To use more filters, click **More filters** ③.

   ![Audit logs page with filters, date range, More filters, Export CSV and the eye icon](/static/img/cloud/user-guide/2-10-audit-logs.webp)

The list shows the **Time**, **Event**, **Status**, **User**, **IP address** and **Details** of each event.

## Export the audit log

1. Set the filters and the date range that you need.
2. Click **Export CSV** ④.

The page downloads the list as a CSV file.

## View the details of an event

1. In the list, find the event.
2. Click the eye icon ⑤ in the **Action** column of the event.
3. In the **Audit event details** dialog, read the event. The dialog shows these items:

   | Item | Description |
   | --- | --- |
   | **Event** ① | What happened. |
   | **User** ② | Who did it. |
   | **Object** ③ | What changed. |
   | **Correlation ID** ④ | An ID for the event. Click the copy icon to copy it, for example to send it to support. |
   | **Details (JSON)** ⑤ | Extra data, if any. If there is none, the dialog shows "No additional details recorded." |

   The dialog also shows the **Time**, **Status**, **Source**, **Category**, **IP address** and **Organizational Unit** of the event.

   ![Audit event details dialog: event, user, object, correlation ID and details](/static/img/cloud/user-guide/2-10-audit-details.webp)

4. Click **Close**.
