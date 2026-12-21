---
title: "Test an agent"
description: "Run the agent directly in Studio and see the result in the Debug tab before deployment."
id: test
sidebar_label: "Test an agent"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Test an agent

Run the agent directly in Studio and see the result in the Debug tab before deployment.

**Required permissions:** Developer

## Steps

1. On the **Agent Designer** page, open the ⋮ menu next to **Save** and choose **Test agent**.
2. Conversational agent: choose a **Guardrail** and add **Input Parameters** if needed, click **Test**, then chat in the test window. Worker agent: enter the **Input Parameters** (the `content` parameter is preset; at least one parameter is needed), then click **Test**.

   ![Conversational agent test dialog: Guardrail, Input Parameters with an Add Parameter button; Cancel and Test buttons](/static/img/ai-agent-platform/studio/agent-test-dialog.webp)
3. The system shows "Test is started" and opens the **Debug** tab so you can follow each step of the agent.
4. When finished, open the ⋮ menu and choose **Stop Testing**. To run again, choose **Retest agent**.

## Failure handling

- "Input Required": a worker agent needs at least one input parameter to be tested.

## Preparation guides

- [Create a new agent](create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

