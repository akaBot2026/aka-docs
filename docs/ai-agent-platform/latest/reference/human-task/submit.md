---
title: "Human task submission rules"
description: "Only pending tasks can be submitted, each task only once, and the response cannot be empty."
id: submit
sidebar_label: "Human task submission rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Human task submission rules

Only pending tasks can be submitted, each task only once, and the response cannot be empty.

**Requirement level:** Required

- A response is required.
- A submitted task cannot be submitted again ("Human task already completed or expired").
- If submission fails, the system's message is shown, or "Failed to Update Human Task!".

## Used in these guides

- [Complete a human task](../../guides/human-task/complete.md) — Open a pending task, read it, answer it the way the task type expects and submit it so the agent continues.
