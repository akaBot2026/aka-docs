---
title: "Requests from invoices"
description: "Users want to select multiple invoices already processed in Invoice Management and create a payment request, with each invoice as an expense item."
id: create-request
sidebar_label: Requests from invoices
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Requests from invoices

Users want to select multiple invoices already processed in Invoice Management and create a payment request, with each invoice as an expense item.

**When to use:**

- Users are in Invoice Management and want to pay invoices that haven't been added to a payment request.
- Users want to group multiple invoices from a vendor into one payment request.

The request is created as a draft with expense items prefilled from the invoices. Users can review it, complete it, and submit it as described in [Creating a request](../requests/create-draft.md#start-a-request).

## Before you start

- **[Invoice access](find-invoice.md#invoice-access)** — An uploaded invoice belongs to the uploader's unit; an invoice from Email, AkaConnect, the e-invoice portal or the APA pipeline belongs to the unit selected for its mailbox or account, or waits in **Unallocated** when no receiving unit is selected (**All units**) (see [Invoice allocation](allocate-unit.md)). The unit and its parent units can view it; administrators and operators can see all units.
- **Invoice status is Ready.** If not, see [Handle paused invoices](review-check.md#handle-paused-invoices).

## Steps

1. Open **Invoice Management** and go to the **No Payment Request Created** tab.

2. Select the checkboxes at the beginning of the rows (2) for the Ready invoices to pay (up to 50), or select the checkbox in the header to select all invoices on the page. The action bar displays "N selected".

   ![No Payment Request Created tab: (2) checkboxes selected for two Ready invoices, the action bar showing 2 selected and Deselect, (3) the Create Payment Request button](/static/img/create-request-select.webp)

3. Click **Create Payment Request** (3). The **Select Request Type** dialog opens.

4. Select a **Request Type** (4) and fill in the overview fields it requires (for example, request purpose and payee).

   ![Select Request Type dialog: (4) Request Type field, Request Purpose and Payee fields, (5) Create Payment Request button](/static/img/create-request-dialog.webp)

5. Click **Create Payment Request** (5). The system creates a draft request with a document number and opens **Create Process** at the **Overview** step with the fields you just filled in. The request total equals the total of the invoices.

6. Click **Continue** to go to **Expense Details**: each invoice appears as an expense line with its invoice number, description, and total prefilled. Review and edit the details, then continue as you would when creating a request: [Create a request and complete it through the Review step](../requests/create-draft.md#fill-in-a-request), then submit it at [Submit a request](../requests/submit.md).

## Result

- [Start a request](../requests/create-draft.md#start-a-request) — A request is in Draft status in the creation process and has a document number.

## Troubleshooting

- If a checkbox or the Create Payment Request button is disabled, or you see "Some invoices are still being processed" / "Invoice is already included in payment request …", see [Requirements for creating a payment request from invoices](#request-creation-rules).
- If you close the page before finishing, the draft has already been created. Reopen it from **Payment Requests** → **My Requests**.

## Request creation rules

Only Ready invoices can be selected, with a maximum of 50 invoices per request. Only request types that support invoices can be used.

- Only invoices with the **Ready** status can be selected. An invoice that is already included in another payment request (for example, a rejected request) can be selected again if it is Ready. If an invoice is not ready when you submit, the system displays "Some invoices have not finished processing".
- You can include up to 50 invoices per request. Once you reach 50, the remaining checkboxes are disabled.
- The **Select request type** dialog lists only published request types that use invoices in the expense report. If no such types are available, the **Create payment request** button is disabled and the hint "No request types support invoices" is displayed.
- You cannot create a payment request with an invoice that is already included in an active request. The system displays "Invoice is already included in payment request …".
- When an invoice is already included in a payment request, its details are locked and cannot be edited ("Invoice is already included in a payment request and cannot be edited.").
