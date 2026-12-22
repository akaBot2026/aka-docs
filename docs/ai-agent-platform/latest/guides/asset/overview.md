---
title: "Assets"
description: "Guides for Assets."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Assets

Guides for Assets.

## Manage shared values for agents (Assets)

Create, edit or delete assets, which are values such as limits, emails or tokens that agents and workflows read when they run.

**When to use:**

- Several agents need the same configuration value, for example an approval limit or a notification email
- A token or password must be stored without writing it into the workflow
- A configuration value must change without editing and republishing the agent

Assets have five types: String, Number, Boolean, Secret and Object (JSON).

- [Create an Asset](create.md) — Store a shared value (string, number, true/false, secret, JSON) for agents and workflows to read when they run.
- [Edit an Asset value](edit.md) — Change the description, tags or value of an existing asset.
- [Delete an Asset](delete.md) — Delete an asset that is no longer used, after making sure no agent or workflow needs it.
