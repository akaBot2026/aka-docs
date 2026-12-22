---
title: "Upload a skill"
description: "Upload a skill package (.zip with SKILL.md) to Studio. Skills cannot be attached to agents or workflows yet."
id: upload
sidebar_label: "Upload a skill"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Upload a skill

Upload a skill package (.zip with SKILL.md) to Studio. Skills cannot be attached to agents or workflows yet.

> Deprecated.

**Required permissions:** Developer

## Before you start

- **[Skill package requirements](../../reference/skill/package.md)**\
  A skill must be a .zip file of at most 50 MB that contains a SKILL.md with name and description in its frontmatter.

## Steps

1. In Studio, open **Skills** and click **Upload**.

   ![Skills page: skill cards by label; the Upload button is highlighted](/static/img/ai-agent-platform/studio/skill-list.webp)
2. In the **Upload Skill** dialog, choose the `.zip` file.
3. Click **Upload**. The system shows "Skill uploaded successfully".
4. If the skill already exists, choose **Accept** to overwrite it.

## Failure handling

- "Please select a file to upload": no file has been chosen.
- "Failed to upload skill": check the [skill package requirements](../../reference/skill/package.md).

## Features used

- [Studio – build agents and workflows](../access/features/studio.md) — The Studio application for designing agents, workflows, AI models, actions and form templates. Only for the Developer role.

