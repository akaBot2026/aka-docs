---
title: "AI assistant access"
description: "Administrators can enable the AI assistant for users and choose which tools (read files, look up information, draft, approve, and more) it can use."
id: enable-assistant-tools
sidebar_label: AI assistant access
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI assistant access

Administrators can enable the AI assistant for users and choose which tools (read files, look up information, draft, approve, and more) it can use.

**When to use:**

- Users don't see the AI Assistant button in the upper-right corner.
- The assistant reports that a skill requires a tool that isn't enabled.
- Administrators want to allow or block the assistant from reading files, creating drafts, submitting requests, or approving requests.

By default, the assistant has no tools and is hidden from everyone. Enabled tools still respect each user's role permissions.

## Steps

1. In the sidebar, under **Administration**, open **AI Settings** (admins only, on desktop) and select the **Assistant** tab.

2. Expand **Assistant tools** (organized into groups: Requests and tasks, Read files, Lookup, Reports, Notification center, Compose requests, Approvals). Use the **Search tools** field (2) to filter; hover over a tool name to see what it does and which roles it is intended for.

   ![Assistant tools section expanded (38 tools): (2) Search tools field, (3) Select all tools checkbox and Sensitive label, the Requests and tasks, Read files, Lookup, Reports, Notification center, Compose requests, and Approvals groups; (4) Save button beside Discard changes](/static/img/enable-assistant-tools.webp)

3. Select individual tools, a group's checkbox, or **Select all tools** (3). Tools labeled **Sensitive** (3) change data and always ask the user for confirmation in the chat panel; **Reconcile requests** is only for operators and admins.

4. Click **Save** (4) ("Assistant tools saved."), or **Discard changes** to discard unsaved selections.

## Result

**AI Assistant enabled** — An administrator enabled at least one assistant tool used by your role, so the AI Assistant button is now visible.

**Check:** Look for the ✨ "AI Assistant" button at the top of the page (or a floating bubble in the corner of the screen). If it isn't there, the assistant hasn't been enabled for you.

By default, no tools are enabled, so the assistant is hidden from everyone until an administrator enables tools in AI Settings → Assistant → Assistant Tools. Non-admins can't enable tools themselves; ask an administrator.

## Troubleshooting

- "Failed to load assistant tools": the assistant service is not responding, or you don't have permission to manage tools; click **Retry**.
- Enabling a tool does not grant anyone additional permissions: the app still checks each user's permissions for every action.

## Related

- [Skill management](manage-assistant-skill.md) — Administrators can add, edit, disable, or restore a skill (a / command) so the assistant follows the company's processes.
- [Assistant skills](../assistant/skills.md) — Ready-made recipes with steps written in natural language. Users run them using slash commands in the chat panel, and admins manage them.
