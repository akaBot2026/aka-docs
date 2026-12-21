---
title: "View audit logs"
description: "Filter the audit log by entity type, date and hour, then view each record's details."
id: view-audit-logs
sidebar_label: "View audit logs"
sidebar_position: 10
displayed_sidebar: aiAgentPlatformSidebar
---

# View audit logs

Filter the audit log by entity type, date and hour, then view each record's details.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Audit Logs**.
2. Choose the **Entity Type**, choose a day under **Select date**, and choose an **Hour** if needed.
3. Click **Filter**. The table shows **Timestamp**, **User**, **Entity Type**, **Entity**, **Action** and **Source**.

   ![Audit Logs page filtered by entity type User Agent and a date: table of Timestamp, User (agent), Entity Type, Entity (task name), Action EXECUTED, Source](/static/img/ai-agent-platform/control-room/audit-logs.webp)
4. Click the agent name in the **User** column to open the agent, or the task name in the **Entity** column to open the task details.
5. Click the eye icon to see the record's details and its JSON **Payload**.

## Failure handling

- The table is empty after filtering: no task ran on that day or hour. Choose another day or clear the hour.

## Good to know

- **[Audit log scope](../../reference/monitor/audit-log-scope.md)**\
  The audit log currently records only agent task runs, and shows data only after an entity type and a date are chosen.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

