---
title: "Schedule rules"
description: "A schedule needs a name, an agent, a time zone, and a start time (once) or an interval/Cron expression (recurring)."
id: rules
sidebar_label: "Schedule rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Schedule rules

A schedule needs a name, an agent, a time zone, and a start time (once) or an interval/Cron expression (recurring).

**Requirement level:** Required

- Required: "Name is required", "Agent is required", "Time zone is required".
- **Once**: "Start time is required for ONCE".
- **Recurring**: needs an **Interval Unit** and an **Interval Value** ≥ 1; the advanced unit (ADVANCED) needs a
  **Cron Expression**.
- Only a scheduled schedule can be **Paused**; only a paused schedule can be **Resumed**.

## Used in these guides

- [Create a schedule to run an agent](../../guides/schedule/create.md) — Make an agent run once at a set time or repeat on a cycle.
