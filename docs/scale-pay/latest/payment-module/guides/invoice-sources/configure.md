---
title: "Source settings"
description: "Administrators can choose which sources send invoices to Invoice Management (uploads, email, the e-invoice portal, AkaConnect, or Autonomous Payment Agent) and configure formats, sync frequency, an…"
id: configure
sidebar_label: Source settings
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Source settings

Administrators can choose which sources send invoices to Invoice Management (uploads, email, the e-invoice portal, AkaConnect, or Autonomous Payment Agent) and configure formats, sync frequency, and e-invoice portal checks.

**When to use:**

- A user reports that they cannot upload an invoice because uploads are disabled.
- An administrator wants invoices to be checked on the e-invoice portal as soon as they are received.
- An administrator wants to choose invoice intake channels and sync frequency.

**Required permission:** admin

The Administration → Invoice configuration → Incoming invoices page determines which sources are enabled and what files each source accepts, as well as how often it syncs.

Administration → Invoice configuration → Incoming invoices: enable or disable sources, add email mailboxes and e-invoice portal accounts, and connect AkaConnect and AkaPay. Administrators only.

![Administration → Invoice configuration → Incoming invoices: the User upload card, the Email card with 1 mailbox, the Scheduled download from GDT card turned off, the AkaConnect connection card expanded with its connected mailbox, Sync frequency, Accepted formats, Maximum file size and Check on e-invoice portal, and the AkaPay account card turned off](/static/img/incoming-invoices-payment-module-2026-12-15.webp)

There are 5 sources: **User upload**, **Email** (reads invoices attached to messages in invoice mailboxes; see [Email](connect-mailbox.md)), **Scheduled download from GDT** (scheduled downloads from the General Department of Taxation's e-invoice portal), **AkaConnect connection** (Gmail, Outlook), and **AkaPay account** (invoices from an APA pipeline). Invoices from enabled sources appear on the Invoice Management page.

Only administrators (and organization owners) can open the page (**Administration** → **Invoice configuration** → **Incoming invoices**) and save settings; other users cannot open the page or save settings (403 error). The page is available on desktop only and cannot be opened on a phone. Operators cannot access this page, but they can click **Sync now** on a source card in Invoice Management.

## Steps

1. Open **Administration** → **Invoice configuration** → **Incoming invoices** (on a desktop computer).
2. Each source is a card. Click the arrow on the left of a card to expand it and see its settings. The page has no **Unit** field: settings apply to the whole organization, and the receiving unit is chosen for each mailbox, connection or account when you add it (see [Source scope](overview.md#source-scope)).
3. Enable or disable the toggle on each source card (labeled **Enabled** / **Disabled**): **User Upload**, **Email**, **Scheduled download from GDT**, **AkaConnect connection**, **AkaPay account**.
4. For sources that receive files (User Upload, Email, AkaConnect), select **Accepted formats** (XML, PDF, Images) and **Maximum file size per file** (5, 10, or 15 MB).
5. Enable **Check on the e-Invoice Portal** ("Automatically check after upload" / "after receipt") for sources that need to check invoice and seller details as soon as they are received.
6. Select a **Sync frequency** for Email, AkaConnect and AkaPay (Every 5/15/30 minutes, Every hour), and set a **Download schedule** for **Periodic download from GDT**.
7. Click **Save changes**. The message "Invoice source configuration saved" appears.

## Result

**User Upload enabled** — The User Upload invoice source is enabled, so users can upload invoice files to the Invoice Management page.

**Check:** Invoice Management does not show the warning "Upload source is turned off. Turn it back on in Admin › Incoming Invoices" and has a "User Upload" source card with an Upload button. For administrators: in Administration → Invoice configuration → Incoming invoices, the "User Upload" card shows "Enabled".

This source is enabled by default. This is an organization-wide setting, not configured separately for each unit. Regular users cannot enable it themselves; an administrator is required.

## Troubleshooting

- Where to choose the unit that receives invoices: [Invoice source settings: organization-wide or unit-specific](overview.md#source-scope).
- Enabling a source alone is not enough to receive invoices through email, the e-Invoice Portal, AkaConnect, or Autonomous Payment Agent: you must also configure a mailbox or account. See [Add a mailbox](connect-mailbox.md#add-a-mailbox), [Download invoices periodically from the General Department of Taxation e-Invoice Portal](connect-tax-portal.md), [Connect AkaConnect](connect-akaconnect.md), and [Connect APA account](connect-apa.md).

## Notes

- **[Source scope](overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

## Related

- [Invoice upload](../invoices/upload.md) — In Invoice Management, click Upload on the User Upload card, select an XML/PDF/image or ZIP file, and click Upload; the system automatically reads each invoice.
