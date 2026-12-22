---
title: "Agent name and version rules"
description: "Agent names are unique, the Runbook is required, and every save needs a semver version greater than the current one."
id: versioning
sidebar_label: "Agent name and version rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Agent name and version rules

Agent names are unique, the Runbook is required, and every save needs a semver version greater than the current one.

**Requirement level:** Required

- **Name** is 1–255 characters long and must not match another agent ("Agent with name … already exists").
- **Runbook** is required. **Description** and **Welcome Message** are at most 2000 characters.
- **New Version** must be valid semver and greater than the current version: "Version must be valid semver (e.g.
  1.0.0) and greater than current version". Otherwise the system shows "New version must be greater than current version".
- Conversational agents are always in Single Agent mode.
- Archiving an agent cannot be undone; an archived agent cannot be cloned.

## Used in these guides

- [Create a new agent](../../guides/agent/create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.
- [Design and save an agent version](../../guides/agent/design-and-save.md) — Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template.
