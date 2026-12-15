---
title: "Skill management"
description: "Administrators can add, edit, disable, or restore a skill (a /command) so the assistant follows company procedures."
id: manage-assistant-skill
sidebar_label: Skill management
sidebar_position: 7
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Skill management

Administrators can add, edit, disable, or restore a skill (a /command) so the assistant follows company procedures.

**When to use:**

- You want the assistant to follow your company’s process for creating requests or reports.
- You want to add a new /command or undo edits to an existing skill.

A skill is a sequence of steps written in natural language that uses enabled tools.

## Steps

1. In the sidebar, under **Administration**, open **AI Settings** (available to administrators on desktop) and select the **Assistant** tab.

2. Open the **Skills** section (the four built-in skills are labeled **Available**; each row has an enable/disable toggle (2). If the assistant is missing a tool required by a skill, the row displays "Tools to enable:" (2), followed by the tool name).

   ![The Skills section is expanded: four built-in skills (/ban-ke, /bao-cao, /hoa-don, /nhap-tay), each with an (2) enable/disable toggle and a Tools to enable message; the (3) Add skill button and pencil edit icons appear next to the Restore defaults icon](/static/img/manage-assistant-skill.webp)

3. Click **Add skill** (3) (up to 50 skills per organization), or click the pencil icon (3) on a row to edit a skill. The dialog includes **Name**, **Command** (users type /command in the chat box; use lowercase letters, numbers, and hyphens (-), and make sure the command is unique), **When to use**, **Steps** (type @ to insert a tool), and the **Show on welcome screen** toggle.

4. Click **Save** ("Skill saved.").

5. To discard changes to a built-in skill (a row labeled **Modified**), click the circular arrow **Restore defaults** icon and confirm. Skills added by your organization have a **Delete** button instead (this action cannot be undone).

6. Enable the tools required by the skill in the **Assistant tools** section ([Enable assistant tools](enable-assistant-tools.md)). The skill only runs for users whose assistant has all the required tools enabled.

## Related

- [Assistant skills](../assistant/skills.md) — Ready-made recipes with steps written in natural language. Users run them by entering a command beginning with / in the chat box, and administrators manage them.
