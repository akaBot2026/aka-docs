---
title: "Save a workflow version"
description: "Save the current design as a new version; the first save publishes the workflow."
id: save-version
sidebar_label: "Save a workflow version"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Save a workflow version

Save the current design as a new version; the first save publishes the workflow.

**Required permissions:** Developer

## Before you start

- **[Workflow name and version rules](../../reference/workflow/versioning.md)**\
  Workflow names are unique; a new version must be semver greater than the current version; published versions cannot be edited.

## Steps

1. In the **Workflow Builder**, click **Save Workflow**.

   ![Workflow Builder: steps on the canvas from start to end; the Save Workflow button is highlighted](/static/img/ai-agent-platform/studio/workflow-builder.webp)
2. In the **Save Workflow** dialog, check the **New Version** (incremented automatically; it must be greater than the current version).

   ![Save Workflow dialog: New Version 1.2.1 incremented from current version 1.2.0, Changelog, Save Changes button](/static/img/ai-agent-platform/studio/workflow-save-dialog.webp)
3. Enter the **Changelog**.
4. Click **Save Changes**. The builder opens the version you just saved.

## Failure handling

- Version error: use a semver version greater than the current one ([rules](../../reference/workflow/versioning.md)).

## Preparation guides

- [Create a workflow](create.md) — Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.

## Result

- [An agent template is available to deploy](../../troubleshooting/deploy/template-available.md) — The agent or workflow has been saved as a version (published) in Studio, so it appears in Agent Templates in Control Room.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Used in these guides

- [An agent template is available to deploy](../../troubleshooting/deploy/template-available.md) — The agent or workflow has been saved as a version (published) in Studio, so it appears in Agent Templates in Control Room.
