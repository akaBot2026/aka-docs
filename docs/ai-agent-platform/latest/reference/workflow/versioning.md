---
title: "Workflow name and version rules"
description: "Workflow names are unique; a new version must be semver greater than the current version; published versions cannot be edited."
id: versioning
sidebar_label: "Workflow name and version rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Workflow name and version rules

Workflow names are unique; a new version must be semver greater than the current version; published versions cannot be edited.

**Requirement level:** Required

- Duplicate workflow name: 'A workflow with the name "…" already exists'.
- **New Version** must be valid semver ("Invalid version format. Please use semantic versioning (e.g. 1.0.0).") and
  greater than the current version.
- Versions of a published workflow cannot be edited or deleted. The current version cannot be deleted.
- Archiving a workflow cannot be undone.

## Used in these guides

- [Create a workflow](../../guides/workflow/create.md) — Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.
- [Save a workflow version](../../guides/workflow/save-version.md) — Save the current design as a new version; the first save publishes the workflow.
