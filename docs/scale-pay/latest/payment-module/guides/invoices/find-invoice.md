---
title: "Finding invoices"
description: "Users want to find an invoice that has been received (by upload, email, e-invoice portal, AkaConnect, or Autonomous Payment Agent) and view the original file, extracted information, and source."
id: find-invoice
sidebar_label: Finding invoices
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Finding invoices

Users want to find an invoice that has been received (by upload, email, e-invoice portal, AkaConnect, or Autonomous Payment Agent) and view the original file, extracted information, and source.

**When to use:**

- Users need to check whether a supplier invoice has arrived in the system.
- Users want to view invoices that haven't been used to create a payment request.
- Users want to search for an incoming invoice by invoice number, supplier, or tax code.
- Users want to view invoices received by upload, email, e-invoice portal, AkaConnect, or Autonomous Payment Agent.

The Invoice Management page lists all incoming invoices you have permission to view, along with their source, status, and any payment request that has used the invoice.

## Steps

1. Open **Invoice Management** in the sidebar. The top of the page has a card for each enabled source, showing its most recent sync. No cards appear if no sources are enabled.
2. Select the **Payment Request Not Created**, **Payment Request Created**, or **All** tab. Administrators and operators can select a unit from the unit selector in the upper-right corner (clear the selection to show all units).
3. Enter a search term (invoice number, vendor, or TIN), and filter by **Vendor** (the "Name or TIN" field) and **Invoice Date**. Click **Add Filter** to filter by **Status**, **Source**, or **Amount** (From–To, or < 10M, 10–30M, > 30M), then click **Apply** (**Clear** to remove the filters).
4. Hover over an invoice number to preview the extracted information, **Source Information** (the source it was received from), and **Checks** (Is an invoice, Invoice reading, Tax portal lookup: Passed, Failed, or "Not checked" if the source doesn't have lookup enabled).
5. Click a row to open the invoice details page. The original file appears on the left: XML files are displayed as text; images and PDFs can be zoomed in or out using **Fit Width** and **Fit Page**. Click **Download** in the upper-right corner. On the right is the **Invoice Information** card (with the source label in the card's upper corner), where you can edit the information and click **Save**. The checks panel above the card appears only when an invoice is Rejected, Interrupted, has been overridden, or has an e-invoice portal lookup result. Click the ‹ arrow next to the title to return to the list.

## Troubleshooting

- "Invoice not found": the invoice doesn't exist or belongs to a unit you can't see. See [Who can see and manage incoming invoices](#invoice-access).

## Invoice access

Each invoice belongs to one unit, set by its source, and is visible to that unit and its parent units. Administrators and operators can see invoices from all units.

- Each invoice is assigned to a unit as soon as it is received: an uploaded invoice goes to the uploader’s unit; an invoice from Email, AkaConnect, the e-invoice portal or the APA pipeline goes to the unit selected for its mailbox or account. If no receiving unit is selected for it (**All units**), the invoice waits in **Unallocated** until a department lead, operator or admin assigns it: see [Invoice allocation](allocate-unit.md). Members of that unit, its unit head, and the heads of all parent units can see the invoice. If the uploader does not belong to a unit, only that uploader can see the invoice.
- Administrators, operators, and organization owners can see invoices from all units.
- Anyone who can see an invoice can also use **Retry** and **Overrule**, and edit information extracted from that invoice. If an invoice is not visible to you, the system reports "Invoice not found".
- **Sync now** on the source card in Invoice Management is visible only to administrators and operators.
- Duplicates are checked within a unit: if the same file (with identical content) already exists in the unit, it cannot be added again, regardless of the existing invoice’s status.
