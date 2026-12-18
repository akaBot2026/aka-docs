---
title: "Control Room – operate agents"
description: "The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators."
id: control-room
sidebar_label: "Control Room – operate agents"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Control Room – operate agents

The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

**Required permissions:** IT Operator

Control Room (path `/control-room`; the app switcher at the top of the page shows "Admin Portal") is for the
**IT Operator** role (`akb-it-operator`): "Manages and monitors operations in the control room."

The sidebar has **Dashboard** and these groups:

- Agent Management: My Agents, Agent Templates, Schedules, Chat Widget
- Data & Knowledge: Knowledge Bases, Guardrails, Asset, Storage
- Integrations: Credential Connections, Webhook Endpoints, API Key
- Organization: Team Management, User Management
- Monitoring: Statistics, Audit Logs

## Screens

- ![Trigger Detail page: table of received event data and Created At](/static/img/ai-agent-platform/control-room/trigger-detail.webp)
- ![User detail page, User Details tab: ID, Email, First name, Last name, Roles, Labels; Agent Permissions tab](/static/img/ai-agent-platform/control-room/user-detail.webp)
- ![User profile page: First name, Last name, Roles, Labels, Created date, Updated date](/static/img/ai-agent-platform/control-room/profile.webp)

## Used in these guides

- [Create an Asset](../../asset/create.md) — Store a shared value (string, number, true/false, secret, JSON) for agents and workflows to read when they run.
- [Delete an Asset](../../asset/delete.md) — Delete an asset that is no longer used, after making sure no agent or workflow needs it.
- [Edit an Asset value](../../asset/edit.md) — Change the description, tags or value of an existing asset.
- [Create a chat widget](../../chat-widget/create.md) — Create a chat widget linked to conversational agents, and set its allowed origins, visibility and appearance.
- [Embed a chat widget in a website](../../chat-widget/embed.md) — Get the chat widget's embed code and paste it into the website's head section.
- [Edit the configuration of a deployed agent](../../deploy/configure.md) — Change the configuration parameters of a running agent, save them as a new configuration version, or roll back to a previous version.
- [Create a new task for a worker agent](../../deploy/create-task.md) — Run a worker agent once with input data entered manually in Control Room.
- [Deploy an agent from a template](../../deploy/from-template.md) — Create a running agent in My Agents from a published agent template, with its configuration and guardrail.
- [Grant access to an agent](../../deploy/grant-permission.md) — Allow users, teams or external systems (API keys) to use a deployed agent.
- [Upgrade an agent to the template's latest version](../../deploy/upgrade.md) — Move a deployed agent to the template's latest version after the agent is saved again in Studio.
- [Create a guardrail](../../guardrail/create.md) — Create a guardrail that blocks denied topics, harmful content, words and sensitive information for conversational agents.
- [Create an API key](../../integration/create-api-key.md) — Create a scoped API key for an external system to call the platform's API.
- [Create a credential connection](../../integration/create-connection.md) — Link a specific account (for example Google) based on a credential, and authorize it if it uses OAuth.
- [Create a webhook endpoint](../../integration/create-webhook.md) — Create a webhook URL so external systems can send events to the platform, with authentication and response settings.
- [Add a data source to a knowledge base](../../knowledge/add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
- [Choose a knowledge base for a deployed agent](../../knowledge/attach-to-agent.md) — Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.
- [Create a knowledge base](../../knowledge/create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).
- [Sync a knowledge base](../../knowledge/sync.md) — Fetch new data from the sources or reprocess all documents of a knowledge base.
- [Test a knowledge base's answers](../../knowledge/test.md) — Ask the knowledge base a test question and see the answer along with the content it found.
- [Upload documents to a knowledge base](../../knowledge/upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
- [Arrange and edit cards on the Dashboard](../../monitor/arrange-dashboard.md) — Change the order, title or size of cards, or remove cards from the Dashboard.
- [Ask for figures in natural language](../../monitor/ask-statistics.md) — Ask a question in plain words in Human Query mode so the system builds the query and draws the chart.
- [View an agent's predefined metrics](../../monitor/metrics-statistics.md) — Choose a predefined metric for the agent in Metrics Query mode to see a chart right away.
- [Pin a chart to the Dashboard](../../monitor/pin-to-dashboard.md) — Pin a result card from Statistics so it appears on the Control Room Dashboard.
- [Chart an agent's figures over time](../../monitor/raw-statistics.md) — Choose an agent, figure keys and a time range to draw a chart in Raw Query mode.
- [View audit logs](../../monitor/view-audit-logs.md) — Filter the audit log by entity type, date and hour, then view each record's details.
- [Add a user directly](../../organization/add-user.md) — Create a user account with a password and roles, without sending an invitation.
- [Create a team and add members](../../organization/create-team.md) — Create a team of users to assign human tasks and grant agent access by team.
- [Invite users by email](../../organization/invite-user.md) — Send an email invitation with roles; users who already have an account get the roles right away.
- [Create a schedule to run an agent](../../schedule/create.md) — Make an agent run once at a set time or repeat on a cycle.
- [Add content to a vector store](../../storage/add-vector-item.md) — Add a piece of text or a file to a vector store to index it.
- [Create a vector store](../../storage/create-vector-store.md) — Create a vector store with a parse type, chunking and embedding model to index content.
- [Delete files from Storage](../../storage/delete-files.md) — Delete one file or several selected files from Storage.
- [Find, view and download files](../../storage/find-file.md) — Filter files by who uploaded or handled them, view the details and download the file.
- [Test search in a vector store](../../storage/test-vector-store.md) — Ask a question to see which content chunks the vector store returns.
- [Upload a file to Storage](../../storage/upload-file.md) — Upload a file to Storage and set its expiration.
