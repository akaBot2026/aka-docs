---
title: "E-invoice portal"
description: "An administrator wants the system to automatically download incoming invoices for a tax identification number from the General Department of Taxation E-Invoice Portal on a schedule."
id: connect-tax-portal
sidebar_label: E-invoice portal
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# E-invoice portal

An administrator wants the system to automatically download incoming invoices for a tax identification number from the General Department of Taxation E-Invoice Portal on a schedule.

**When to use:**

- The company wants all purchase invoices on the E-Invoice Portal to be automatically imported into the system without waiting for suppliers to send them.
- The administrator wants to periodically download invoices for a tax identification number from the E-Invoice Portal.

**Required permission:** admin

Each E-Invoice Portal account is a lookup account for one tax identification number. You choose its receiving unit when you add it.

## Steps

1. Open **Administration** → **Invoice configuration** → **Incoming invoices**.
2. On the **Scheduled download from GDT** card, turn on the toggle if it is **Disabled**.
3. Set the **Download schedule** (Daily, Twice daily, Weekly (Monday)) and the time in the **at** field; **Scope per download** (Today only, the last 3, 7, or 30 days); **Invoice type** (Tax authority-coded, Uncoded, Generated from a POS); **Invoice template symbol** (1–9). Click **Save changes**.
4. Under **Tax e-Invoice Portal accounts**, click **Add account**. The **Add Tax e-Invoice Portal account** dialog opens (for an account used to look up invoices on hoadondientu.gdt.gov.vn).
5. In **Receiving unit**, choose the unit that owns this tax ID:
   - Leave it empty (**All units**): invoices go to **Unallocated** and are assigned to a unit manually; see [Invoice allocation](../invoices/allocate-unit.md).
   - Select one unit: invoices received through it go to that unit automatically.
6. Enter the **Unit name** (the name on the tax registration, optional), **Portal username** (usually the tax ID), and **Password**.
7. Click **Test connection** and wait for "Connection successful", then click **Add**. The account appears in the list with one of these statuses: Not downloaded, Downloading, Downloaded, Partially downloaded, Authentication error, or Unable to connect (along with the last download time and most recent error, if any).
8. To download immediately without waiting for the schedule, go to **Invoice management** and click **Sync now** on the **Scheduled download from GDT** source (only administrators and operators can see this button; the command runs for all of the organization's Tax e-Invoice Portal accounts that are not currently downloading).

## Troubleshooting

- "Authentication error" or "Account locked": check the username and password on hoadondientu.gdt.gov.vn. "Unable to connect": the e-Invoice Portal is not responding; try again later.
- "This portal username has already been added.": the account already exists. Use **Edit** to change the password (leave it blank to keep the current password).
- **Sync now** skips accounts with **Authentication error** (the button is disabled if all accounts have errors); update the password first. "Unable to start sync": the source is turned off or experiencing a temporary issue.

## Notes

- **[Source scope](overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

## Related

- [Source settings](configure.md) — In Administration → Invoice configuration → Incoming invoices, enable or disable each source, adjust the format, capacity, Check on the e-Invoice Portal, and frequency, then click Save changes.
