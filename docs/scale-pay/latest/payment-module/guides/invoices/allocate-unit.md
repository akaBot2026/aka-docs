---
title: "Invoice allocation"
description: "Every incoming invoice belongs to one unit, and the unit decides who can see and use it. The unit is set by the invoice's source."
id: allocate-unit
sidebar_label: Invoice allocation
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invoice allocation

Every incoming invoice belongs to one unit, and the unit decides who can see and use it. The unit is set by the invoice's source. When a mailbox or source account has no single receiving unit (**All units**), its invoices wait in **Unallocated** until someone assigns each one to a unit.

**When to use:**

- Invoices from a shared mailbox or source account are waiting in **Unallocated**.
- An invoice belongs to a different unit from the one it was assigned to.

**Required permission:** department lead (for the units they lead), operator or admin. Members can view **Unallocated** invoices but cannot assign them.

## How an invoice gets its unit

| Source | Unit of the invoice |
| --- | --- |
| **Upload** | The unit of the person who uploads the invoice. |
| **Email**, **AkaConnect**, **E-invoice portal**, **APA pipeline** | The **Receiving unit** selected for the mailbox, connection or account when it was added. If **Receiving unit** is left empty (**All units**), the invoice goes to **Unallocated** and must be allocated manually. |

- Allocation is needed only for invoices in **Unallocated**. Invoices from uploads, and from mailboxes and accounts with a receiving unit, are assigned automatically.
- To choose the receiving unit of a mailbox or account, see [Email](../invoice-sources/connect-mailbox.md), [AkaConnect](../invoice-sources/connect-akaconnect.md), [E-invoice portal](../invoice-sources/connect-tax-portal.md) and [APA pipeline](../invoice-sources/connect-apa.md).

## Allocate an invoice to a unit

1. Open **Invoice Management** in the sidebar.
2. Open the **Unallocated** list. It shows invoices received through mailboxes and accounts whose receiving unit is **All units**.
3. Select one or more invoices. Open an invoice first if you need to check the buyer, the supplier or the original file to decide which unit it belongs to.
4. Click **Assign unit**, choose the unit, then confirm.
   - A department lead can choose only the units they lead.
   - An operator or admin can choose any unit.
5. The invoice leaves **Unallocated** and belongs to the chosen unit. Members of that unit, its department head and the heads of its parent units can now see it, and it can be added to a payment request like any other invoice.

## Move an invoice to another unit

Operators and admins can move an invoice that has already been allocated, including one assigned automatically to the wrong unit.

1. Open the invoice in **Invoice Management**.
2. Click **Assign unit**, choose the new unit, then confirm.

Department leads and members cannot move an invoice once it belongs to a unit.

## Who can allocate invoices

| Task | Member | Department lead | Operator | Admin |
| --- | --- | --- | --- | --- |
| View **Unallocated** invoices | ✓ (view only) | ✓ | ✓ | ✓ |
| Assign **Unallocated** invoices to a unit | — | To a unit they lead | Any unit | Any unit |
| Move an allocated invoice to another unit | — | — | ✓ | ✓ |

## Related

- [Finding invoices](find-invoice.md#invoice-access) — Who can see an invoice once it belongs to a unit.
- [Requests from invoices](create-request.md) — Turn allocated, Ready invoices into a payment request.
- [User access](../admin/invite-user.md#roles-and-permissions) — Full table of permissions by role.
