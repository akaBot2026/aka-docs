---
title: "Invite a new user to Autonomous Payment Agent - Payment module"
description: "An administrator wants to give a colleague access to Autonomous Payment Agent - Payment module."
id: invite-user
sidebar_label: Invite a new user to Autonomous Payment Agent - Payment module
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invite a new user to Autonomous Payment Agent - Payment module

An administrator wants to give a colleague access to Autonomous Payment Agent - Payment module.

**When to use:**

- A new employee needs to use Autonomous Payment Agent - Payment module.
- An administrator wants to grant a colleague access to Autonomous Payment Agent - Payment module.


Add or invite users by email, then assign their role and unit.


## Ways to do this

- [Add or invite users](how-to/invite-user.md) — In Users, click Add user (check each email) or Invite (multiple emails with the same role).

## Used in guides

- [User roles and permissions](../../reference/access/roles.md) — Autonomous Payment Agent - Payment module has three roles: Member, Operator, and Admin. Unit heads have additional permissions for their unit. The table below lists what each role can do.

## Before you start

- **[Cannot delete or disable while in use](../../reference/admin/directory-delete-guards.md)**\
  A unit cannot be deleted if it has child units, members, requests, or allocations; a group cannot be deleted if it has members or is used by a request type.
- **[User roles and permissions](../../reference/access/roles.md)**\
  Autonomous Payment Agent - Payment module has three roles: Member, Operator, and Admin. Unit heads have additional permissions for their unit. The table below lists what each role can do.

## Steps

[Add or invite users](how-to/invite-user.md)

1. [Add or invite users](how-to/invite-user.md)
   1. In the sidebar, under **Administration**, open **Users** (1).
      ![Users page: (1) Users in the sidebar, (2) Add user button, (3) Invite button; Name, Status, Last active, Unit table](/static/img/invite-user-list-payment-module.webp)
   2. To add one person: click **Add user** (2), enter an email, then click **Continue** (2). Follow the validation result:
      ![Add user to Autonomous Payment Agent - Payment module dialog: (2) Email field and Continue button](/static/img/invite-user-dialog-payment-module.webp)
   3. To invite multiple people: click **Invite** (3), enter each email (press Enter to add an email), select a **Role** (Member by default), then click **Save**. The page displays "User invited". Invitees set their own password the first time they sign in. They receive an email and join through Join company from invitation (akabot-identity).
   4. For a pending invitation, use **Resend invitation** or **Revoke invitation**.
   5. In the row's **Actions** menu, set the **Approval group**, **Unit**, or **Role** (Member, Operator, Admin; see [permissions for each role](../../reference/access/roles.md)); **Reset signing password**; or **Disable** (**Reactivate** to enable the user again).

## Troubleshooting

### [Add or invite users](how-to/invite-user.md)

- Email validation fails: "Unable to validate this email. Please try again." You cannot disable the account owner, department head, or last administrator. See [Cannot delete or disable while in use](../../reference/admin/directory-delete-guards.md).
