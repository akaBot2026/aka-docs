---
title: "Admin"
description: "Manage users, organization structure, approval groups, working time and AI settings."
id: overview
sidebar_label: Admin
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Admin

Manage users, organization structure, approval groups, working time and AI settings.

## Pages in this section

- [User access](invite-user.md) — An administrator wants to give a colleague access to Autonomous Payment Agent - Payment module.
- [Organization structure](manage-organization.md) — An administrator wants to add a department, move people between units, or assign a department head.
- [Approval groups](manage-approval-group.md) — An administrator wants to change the approver at a step in an approval flow by editing the group members.
- [Working time](set-working-time.md) — Administrators want to adjust working hours and days off used to calculate processing deadlines.
- [AI assistant access](enable-assistant-tools.md) — Administrators can enable the AI assistant for users and choose which tools (read files, look up information, draft, approve, and more) it can use.
- [Skill management](manage-assistant-skill.md) — Administrators can add, edit, disable, or restore a skill (a /command) so the assistant follows company procedures.
- [Assistant instructions](set-assistant-instructions.md) — An administrator wants to add organization-specific notes so the assistant uses the right names and tone and reminds users about policies.
- [AI models](ai-models.md) — AI Settings has two independent models: the **Document processing model** (reads invoices, splits document bundles, checks reconciliation rules) and the **Assistant model** (answers in the assistant chat). Each can use Autonomous Payment Agent - Payment module AI (recommended, no key required) or your organization's own AI provider, and the two can be different.
- [AI token usage](view-ai-usage.md) — Administrators can view AI token usage by day and user for document processing and the assistant.

## Deletion limits

A unit cannot be deleted while it has child units, members, requests, or allocations. A group cannot be deleted while it has members or is assigned to a request type.

**Units**: A unit cannot be deleted if it has child units, members, requests created for it, or budget allocations; the "Delete unit" button is disabled and the reason is displayed. **Approval groups**: A group cannot be deleted if it has members or a request type has an approval step assigned to it. **Users**: The organization owner, a user who is currently the head of a unit, or the last administrator cannot be disabled; the role of the last administrator cannot be downgraded either.
