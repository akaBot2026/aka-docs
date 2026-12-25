---
title: "Create a workflow"
description: "Create a new workflow from scratch or import it from a JSON file, then open the workflow builder."
id: create
sidebar_label: "Create a workflow"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a workflow

Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.

**Required permissions:** Developer

## Before you start

- **[Workflow name and version rules](../../reference/workflow/versioning.md)**\
  Workflow names are unique; a new version must be semver greater than the current version; published versions cannot be edited.

## Steps

1. In Studio, open **Workflows Builder**.

   ![Workflows page: workflow cards; the Import and Create Workflow buttons are highlighted](/static/img/ai-agent-platform/studio/workflow-list.webp)
2. Create the workflow from scratch or from an exported JSON file? (see **Choose a method** below)
3. The system opens the **Workflow Builder**. Drag and drop steps to design the workflow.

## Choose a method

### Create the workflow from scratch or from an exported JSON file?

- [Create a workflow from scratch](create-blank.md): Start a new workflow
- [Import a workflow from a JSON file](import.md): You already have a JSON file exported from another workflow

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

## Available methods

- [Create a workflow from scratch](create-blank.md) — Create an empty workflow with the Create New Workflow dialog.
- [Import a workflow from a JSON file](import.md) — Create a workflow from a JSON file exported with Export Json.

## Used in these guides

- [Save a workflow version](save-version.md) — Save the current design as a new version; the first save publishes the workflow.
- [Test a workflow](test.md) — Run the workflow in Studio with input parameters and see the result in the Debug tab.
