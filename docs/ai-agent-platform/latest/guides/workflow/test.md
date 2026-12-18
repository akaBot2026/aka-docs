---
title: "Test a workflow"
description: "Run the workflow in Studio with input parameters and see the result in the Debug tab."
id: test
sidebar_label: "Test a workflow"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Test a workflow

Run the workflow in Studio with input parameters and see the result in the Debug tab.

**Required permissions:** Developer

## Steps

1. In the **Workflow Builder**, open the ⋮ menu next to **Save Workflow** and choose **Test Workflow**.

   ![Workflow Builder with the ⋮ menu next to Save Workflow open: Export Json, Test Workflow](/static/img/ai-agent-platform/studio/workflow-more-menu.webp)
2. Enter the **Input Parameters**. For a conversational workflow, you can choose a **Guardrail**.

   ![Workflow test dialog: Input Parameters section with an Add Parameter button, Cancel and Test buttons](/static/img/ai-agent-platform/studio/workflow-test-dialog.webp)
3. Click **Test** and see the result in the **Debug** tab.
4. When finished, choose **Stop Testing** in the ⋮ menu.

## Failure handling

- A worker workflow does not run during testing: the worker must have a TASK_DOMAIN environment variable that matches
  the value shown in the test dialog.

## Preparation guides

- [Create a workflow](create.md) — Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

