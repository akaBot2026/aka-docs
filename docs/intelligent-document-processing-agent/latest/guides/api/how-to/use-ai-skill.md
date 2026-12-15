---
title: "Integrate with the AI Integration Skill"
description: "Download the Intelligent Document Processing Agent API skill and let an AI coding assistant implement the integration in your project."
id: use-ai-skill
sidebar_label: "Integrate with the AI Integration Skill"
sidebar_position: 7
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Integrate with the AI Integration Skill

**Required permissions:** `integration.api_key.manage`

## Steps

1. Open **Integration → Documentation** and select the **Skills** tab.

   ![Documentation page, Skills tab: (1) Skills tab, (2) Download SKILL.md button next to Copy Skill, with the How to Use steps below](/static/img/scale-xtract/api/skills-tab.webp)

2. In **AI Integration Skill**, click **Download SKILL.md** (or **Copy Skill**).
3. Add the skill to your AI tool as shown under **How to Use** (for example Claude Code, Cursor or Copilot).
4. Configure the base URL and your API key as environment variables in your project.
5. Ask your AI assistant to integrate Intelligent Document Processing Agent, for example to upload documents, start a job on your pipeline and receive results by webhook.

Download the skill from the same environment (dev, staging or production) you integrate with, and download it again when the API changes.

## Prerequisites to check

- [An active API key exists](../../../troubleshooting/api/key-active.md) — You have an API key with status Active whose full value is stored in the calling system.

## Used in these guides

- [Integrate Intelligent Document Processing Agent into my system via API](../integrate.md) — Connect another application to Intelligent Document Processing Agent to upload documents and receive extraction results automatically.
