---
title: "Studio – build agents and workflows"
description: "The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role."
id: studio
sidebar_label: "Studio – build agents and workflows"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Studio – build agents and workflows

The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

**Required permissions:** Developer

Studio (path `/studio`) has these sections: **Agents Builder**, **Workflows Builder**, **Credentials**,
**Model Providers** (Providers, Models), **Actions** (MCP, Native) and **Form Templates**.

Every section in Studio requires the **Developer** role (`akb-developer`). Users without this role are
redirected to the 403 page "Access Forbidden".

## Screens

- ![Agent versions page: table of Version, Description, Changelog, Updated At](/static/img/ai-agent-platform/studio/agent-versions.webp)
- ![Workflow Versions page: table of Version, Description, Changelog, Created Date](/static/img/ai-agent-platform/studio/workflow-versions.webp)
- ![Action groups list: group cards, Source filter, Add MCP Server and Add Native Group buttons](/static/img/ai-agent-platform/studio/action-groups.webp)

## Used in these guides

- [Add actions to a Native group](../../action/add-native-action.md) — Add actions to a Native group, by entering them manually or importing them from a manifest JSON file.
- [Connect an MCP server](../../action/connect-mcp.md) — Add an MCP server as an action group, test the connection and choose the tools (actions) for agents to use.
- [Create a Native action group](../../action/create-native-group.md) — Create a group to hold self-defined Native actions.
- [Create a new agent](../../agent/create.md) — Create an agent as a draft, choose conversational or worker type, then open the design page.
- [Design and save an agent version](../../agent/design-and-save.md) — Write the Runbook, choose the AI model and tools, then save a new version; saving publishes the agent as a template.
- [Test an agent](../../agent/test.md) — Run the agent directly in Studio and see the result in the Debug tab before deployment.
- [Create a credential](../../credential/create.md) — Create a credential (for example an API key) in Studio so the system can connect to an external service.
- [Create a form template](../../form-template/create.md) — Create a form template with the drag-and-drop builder, for use in human tasks and workflow parameters.
- [Add a Knowledge Base parameter to an agent](../../knowledge/add-parameter.md) — In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base.
- [Add an AI model to a provider](../../model/add-model.md) — Declare a model (for example gpt-4o-mini or an embedding model) that belongs to a provider.
- [Add an AI model provider](../../model/add-provider.md) — Create an AI model provider (for example OpenAI) and attach an API key to it.
- [Upload a skill](../../skill/upload.md) — Upload a skill package (.zip with SKILL.md) to Studio. Skills cannot be attached to agents or workflows yet.
- [Create a workflow](../../workflow/create.md) — Create a new workflow from scratch or import it from a JSON file, then open the workflow builder.
- [Save a workflow version](../../workflow/save-version.md) — Save the current design as a new version; the first save publishes the workflow.
- [Test a workflow](../../workflow/test.md) — Run the workflow in Studio with input parameters and see the result in the Debug tab.
