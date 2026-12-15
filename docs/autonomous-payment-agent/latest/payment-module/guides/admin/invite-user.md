---
title: "User access"
description: "An administrator wants to give a colleague access to Autonomous Payment Agent - Payment module."
id: invite-user
sidebar_label: User access
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# User access

An administrator wants to give a colleague access to Autonomous Payment Agent - Payment module.

**When to use:**

- A new employee needs to use Autonomous Payment Agent - Payment module.
- An administrator wants to grant a colleague access to Autonomous Payment Agent - Payment module.

Add or invite users by email, then assign their role and unit.

## Before you start

- **[Deletion limits](overview.md#deletion-limits)** — You cannot disable the organization owner, a user who is currently the head of a unit, or the last administrator, and you cannot downgrade the role of the last administrator.

## Steps

1. In the sidebar, under **Administration**, open **Users** (1).

   ![Users page: (1) Users in the sidebar, (2) Add user button, (3) Invite button; Name, Status, Last activity, Unit table](/static/img/invite-user-list-payment-module.webp)

2. To add one user: click **Add user** (2), enter an email, then click **Next** (2). Follow the result of the check:

   - Already an Autonomous Payment Agent - Payment module user: no need to add them again.
   - Already a company member: click **Add**; they get access to Autonomous Payment Agent - Payment module immediately, and no email is sent.
   - Has an account but isn't in the company: click **Send invitation**; they receive an email and join after accepting.
   - Doesn't have an account: enter **First name**, **Last name**, and **Temporary password** (at least 6 characters; they change the password when they first sign in), then click **Create account**; copy the password immediately because it is shown only once.

   ![Add user to Autonomous Payment Agent - Payment module dialog: (2) Email field and Next button](/static/img/invite-user-dialog-payment-module.webp)

3. To invite multiple people: click **Invite** (3), enter each email (press Enter to add an email), select a **Role** (Member by default), then click **Save**; the page displays "Users invited," and they set their own password the first time they sign in. Invited users receive an email and join using Join company from the invitation (akabot-identity).

4. For a pending row, use **Resend invitation** or **Revoke invitation**.

5. In the row's **Actions** menu, set the **Approval group**, **Unit**, and **Role** (Member, Operator, Administrator; see [permissions for each role](#roles-and-permissions)), **Reset signing password**, or **Disable** (**Reactivate** to enable the user again).

## Troubleshooting

- "Unable to verify this email. Please try again.": the email check failed; check the address and try again.
- **Disable** or a role change is refused: the user is the organization owner, a unit head or the last administrator; see [Deletion limits](overview.md#deletion-limits).

## Roles and permissions

Autonomous Payment Agent - Payment module has three roles: Member, Operations, and Admin. Department Leads have additional permissions for their departments. The table below lists what each role can do.

Each user has exactly one role, assigned by an administrator under **Administration → Users → Actions → Role** (see **Add or Invite a User**):

- **Member**: create and submit requests, approve requests when assigned, and work with invoices for their department. New users in Autonomous Payment Agent - Payment module are Members (except the organization owner, who is always an Admin).
- **Operations**: all Member permissions, plus access to all requests and invoices, the ability to mark requests as paid, and the ability to manage configuration and budgets.
- **Admin**: all Operations permissions, plus access to **Administration** (users, organization, approval groups, invoice sources, integrations, working hours, and AI settings).

A **Department Lead** is not a role: they are a person assigned as the lead of a department in **Organization Structure**. They keep their existing role and get additional permissions for invoices belonging to that department and its subordinate departments.

Who can approve a step does not depend on their role: the person assigned to that step (based on the request type, department, and approval group) can approve it, even if they are a Member.

### Permissions table

✓ = allowed · — = not allowed

#### Day-to-day work

| Task | Member | Department Lead | Operations | Admin |
| --- | --- | --- | --- | --- |
| Overview, Action Items, Reports | ✓ | ✓ | ✓ | ✓ |
| Budget chart on Overview | — | — | ✓ | ✓ |
| Create, submit, and duplicate payment requests | ✓ | ✓ | ✓ | ✓ |
| Approve, reject, return, or delegate a step | When assigned | When assigned | When assigned | When assigned |
| View requests | Based on visibility rules (1) | Based on visibility rules (1) | All | All |
| Track, share, comment on, and run reconciliation for requests they can view | ✓ | ✓ | ✓ | ✓ |
| Delete other users' comments | — | — | ✓ | ✓ |
| Mark an approved request as **Paid** | — | — | ✓ | ✓ |
| Save a new beneficiary when creating a request | ✓ | ✓ | ✓ | ✓ |
| Personal profile: notifications, signature, auto-replies, AI assistant display preferences | ✓ | ✓ | ✓ | ✓ |
| Use the AI assistant | Tools enabled for the role (2) | Tools enabled for the role (2) | Tools enabled for the role (2) | Tools enabled for the role (2) |

#### Invoices

| Task | Member | Department Lead | Operations | Admin |
| --- | --- | --- | --- | --- |
| Upload invoices | ✓ | ✓ | ✓ | ✓ |
| View invoices | Their department and invoices they uploaded (3) | Also departments they lead and subordinate departments | All departments | All departments |
| Retry, Override, or edit information extracted from visible invoices | ✓ | ✓ | ✓ | ✓ |
| Assign **Unallocated** invoices to a department ([Invoice allocation](../invoices/allocate-unit.md)) | — (view only) | To a department they lead | All departments | All departments |
| Move an allocated invoice to another department | — | — | ✓ | ✓ |
| **Sync Now** on a source card | — | — | ✓ | ✓ |
| Add a new vendor from an invoice | — | — | ✓ | ✓ |

#### Configuration and budgets (desktop only)

| Task | Member | Department Lead | Operations | Admin |
| --- | --- | --- | --- | --- |
| **Budget Management**: Budget Items, Projects, Budget Allocations | — | — | ✓ | ✓ |
| **Configuration → Request Types**: create, edit, and publish workflows | — | — | ✓ | ✓ |
| **Configuration → Shared Rules** (reconciliation) | — | — | ✓ | ✓ |
| **Configuration → Shared Lists**: add, edit, and deactivate (including editing saved beneficiaries) | — | — | ✓ | ✓ |

#### Administration

| Task | Member | Department Lead | Operations | Admin |
| --- | --- | --- | --- | --- |
| **Users**: invite, assign roles, departments, and approval groups | — | — | — | ✓ |
| **Organization Structure**, **Approval Groups**, **Working Hours** | — | — | — | ✓ |
| **Invoice Configuration**: Incoming Invoices (sources, mailboxes, connections), Scheduled Lookup, Logs | — | — | — | ✓ |
| **Integrations** (webhooks, AkaConnect actions) | — | — | — | ✓ |
| **AI Settings**: assistant models, tools, and skills; token usage limits | — | — | — | ✓ |
| Receive notifications when an integration or scheduled lookup fails | — | — | — | ✓ |

Notes:

1. See [Request visibility](../tracking/find-request.md#request-visibility): the creator, anyone assigned to approve or track it, people in the relevant department tree, and anyone it has been shared with.
2. An administrator enables each tool and selects the roles allowed to use it under **AI Settings → Assistant**. By default, the reconciliation tool is available only to Operations and Admins. The assistant can only do what the user can do in the interface.
3. See [Invoice access](../invoices/find-invoice.md#invoice-access). Users who do not belong to a department can only see invoices they uploaded.

### Restrictions on changing roles

- The organization owner is always an Admin; their role cannot be changed.
- You cannot downgrade or deactivate the last active administrator (see [Deletion limits](overview.md#deletion-limits)).
- Access to Autonomous Payment Agent - Payment module is determined by the ScaleX portal; roles, departments, and groups are managed in Autonomous Payment Agent - Payment module.
- Actions outside a user's permissions are denied (403 error), and the corresponding menu item is hidden.
