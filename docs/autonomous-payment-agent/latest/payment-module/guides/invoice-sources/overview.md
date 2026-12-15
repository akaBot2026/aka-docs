---
title: "Invoice sources"
description: "Choose where incoming invoices come from and connect each channel."
id: overview
sidebar_label: Invoice sources
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invoice sources

Choose where incoming invoices come from and connect each channel.

## Pages in this section

- [Source settings](configure.md) — Administrators can choose which sources send invoices to Invoice Management (uploads, email, the e-invoice portal, AkaConnect, or Autonomous Payment Agent) and configure formats, sync frequency, and e-invoice portal checks.
- [Email](connect-mailbox.md) — Administrators connect one or more invoice mailboxes so the system reads invoice attachments from incoming email automatically. Each mailbox is read over IMAP; you sign in to it with your Google or Microsoft account.
- [AkaConnect](connect-akaconnect.md) — Admins want to receive invoice attachments from Gmail or Outlook mailboxes connected through AkaConnect, without adding the mailbox to the Email source.
- [E-invoice portal](connect-tax-portal.md) — An administrator wants the system to automatically download incoming invoices for a tax identification number from the General Department of Taxation E-Invoice Portal on a schedule.
- [APA pipeline](connect-apa.md) — An administrator wants to bring invoices from an Autonomous Payment Agent pipeline into Invoice Management using an API key, filtered by status in Autonomous Payment Agent.

## Source scope

Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

- **Organization-wide**: the toggle of each source, **Accepted formats**, **Maximum file size**, **Check on the e-Invoice Portal**, **Sync frequency**, and the download schedule of Scheduled download from GDT. The page has no **Unit** field; every setting is saved for the whole organization.
- **Per mailbox, connection or account**: when you add an email mailbox, an AkaConnect connection, an e-invoice portal account or an AkaPay account, choose its **Receiving unit** in the dialog. Invoices it receives go to that unit. Leave it empty (**All units**) to send its invoices to **Unallocated**, where they are assigned manually: see [Invoice allocation](../invoices/allocate-unit.md).
- Uploaded invoices always go to the uploader’s unit.
