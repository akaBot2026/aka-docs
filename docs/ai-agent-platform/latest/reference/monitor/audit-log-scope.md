---
title: "Audit log scope"
description: "The audit log currently records only agent task runs, and shows data only after an entity type and a date are chosen."
id: audit-log-scope
sidebar_label: "Audit log scope"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Audit log scope

The audit log currently records only agent task runs, and shows data only after an entity type and a date are chosen.

**Requirement level:** Good to know

- The system records only one entity type, "User Agent": each time an agent runs a task, with the action EXECUTED. Changes
  to users, guardrails or configuration are not recorded.
- The table is empty until you choose an **Entity Type** and a date, then click **Filter**. **Filter** is disabled while
  either is missing.
- Each filter shows one day, optionally narrowed to one hour.

## Used in these guides

- [View audit logs](../../guides/monitor/view-audit-logs.md) — Filter the audit log by entity type, date and hour, then view each record's details.
