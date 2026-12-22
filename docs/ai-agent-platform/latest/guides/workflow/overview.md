---
title: "Workflows"
description: "Guides for Workflows."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Workflows

Guides for Workflows.

## Create and publish a workflow

Design a multi-step process in Studio and save a version to use as an agent template.

**When to use:**

- User wants to automate a multi-step process with branches or approvals
- User has a workflow JSON file and wants to bring it into the system

After it is published, the workflow appears under Agent Templates in Control Room and is deployed like an agent.

- [Save a workflow version](save-version.md) — Save the current design as a new version; the first save publishes the workflow.

## Test a workflow

Run a workflow with sample data in Studio to check each step.

**When to use:**

- User wants to check a workflow before publishing it
- A workflow behaves incorrectly and the user needs to see which step fails

Testing runs the workflow in Studio's test environment.

- [Test a workflow](test.md) — Run the workflow in Studio with input parameters and see the result in the Debug tab.

## Other tasks

- [Create a workflow from scratch](create-blank.md) — Create an empty workflow with the Create New Workflow dialog.
- [Create a workflow](create.md) — Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.
- [Import a workflow from a JSON file](import.md) — Create a workflow from a JSON file exported with Export Json.
