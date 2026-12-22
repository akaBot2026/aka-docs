---
title: "Invoice checks"
description: "Learn why an invoice is not Ready and how to handle it: retry, enter invoice details manually, or override the check result."
id: review-check
sidebar_label: Invoice checks
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invoice checks

Learn why an invoice is not Ready and how to handle it: retry, enter invoice details manually, or override the check result.

**When to use:**

- An invoice is marked Not an invoice or Invalid on the tax portal, but the user knows it is valid.
- An invoice is stuck in Interrupted or Manual input required and cannot yet be selected to create a request.
- The user wants to fix or override an invoice that failed during file classification, data extraction, or e-invoice portal validation.

**On this page:**

- [Handle paused invoices](#handle-paused-invoices)
- [Override a check](#override-a-check)

## Invoice ready

Invoices that have passed the checks (or been overridden or entered manually) are in Ready status and can be selected to create a payment request.

**Check:** In Invoice Management, the invoice's Status column shows "Ready" and its row checkbox is enabled.

![Invoice detail page header with the Ready status label highlighted](/static/img/invoice-ready.webp)

Invoices automatically progress through the statuses Received → Classifying → Reading → Lookup (only when Check on E-invoice Portal is enabled for the source) → Ready, without requiring anyone to take action. If processing stops at "Manual Entry Required," "Interrupted," or "Rejected," the invoice must be handled manually (entered manually, **Retried**, or **Overridden**) before it can move to Ready.

## Handle paused invoices

Open an invoice to see which check stopped. Click Retry for an interruption, or enter the invoice information manually and click Save when manual entry is required.

Each invoice goes through three checks: Is an invoice, Read invoice, and Tax portal lookup. If an invoice stops at a check, it must be handled before it can become Ready.

### Before you start

- **[Invoice access](find-invoice.md#invoice-access)** — An uploaded invoice belongs to the uploader's unit; an invoice from Email, AkaConnect, the e-invoice portal or the APA pipeline belongs to the unit selected for its mailbox or account, or waits in **Unallocated** when no receiving unit is selected (**All units**) (see [Invoice allocation](allocate-unit.md)). The unit and its parent units can view it; administrators and operators can see all units.

### Steps

1. In **Invoice Management**, hover over an invoice number to view the **Checks** section (1): **Is an invoice**, **Read invoice**, then **Tax portal lookup** (when there is no result yet, a lookup is in progress, or the check stopped at this step) or each result row from the e-invoice portal. Each item has one result:

   - Needs attention: Manual entry required, Mismatch, Unable to check, Not checked.
   - Running: Waiting, Running.
   - Completed: Passed, Partially matched, Overridden, Not checked.

   ![Quick-view card displayed when hovering over an invoice number: Type, File, Source information, and (1) the Checks section with Is an invoice: Passed, Read invoice: Passed, Tax portal lookup: Not checked](/static/img/review-check-hover.webp)

2. Click the row to open the invoice. The check panel explains why processing stopped: "Not an invoice," "Invalid on the tax portal," or "Stopped at the file classification / invoice reading / tax portal lookup step," along with the **Tax portal lookup result**.

3. **Interrupted** status: click **Retry** to rerun the step that stopped.

4. **Manual entry required** status (or Ready status when the information was read incorrectly): edit the fields on the **Invoice information** card, click **Add row** to add goods if needed, then click **Save**. If **Check on e-Invoice Portal** is enabled for the invoice's source (and the invoice has not already been validated by the source), the invoice changes to **Looking up** while the lookup runs again; otherwise, it changes immediately to **Ready**.

5. **Rejected** status, or if you believe the invoice is still valid: override it as described in [Override a check](#override-a-check).

### Troubleshooting

- "The invoice status has just changed. Reloaded.": the invoice moved to another step while you were viewing it. Review the new status and try again.
- If saving does not proceed and required fields are highlighted in red: when an invoice requires a lookup on the e-invoice portal, you must provide the seller's Tax identification number, Invoice template, Invoice series, Invoice number, and Total payment amount (field names follow the Invoice document type catalog).
- An invoice that is already included in a payment request cannot be edited. See [Request creation rules](create-request.md#request-creation-rules).

## Override a check

For a Rejected or Interrupted invoice, click Override, enter an optional reason, and confirm. The invoice proceeds, and the person who overrode it and the reason are recorded.

### Steps

1. In **Invoice Management**, open an invoice with the status **Rejected** or **Interrupted**.
2. In the check panel, click **Override**. The **Override check results** dialog opens.
3. Enter a **Reason (optional)**, up to 500 characters.
4. Click **Override**. The check panel displays the **Overridden** label with “by … at …” and the reason; the list also displays the Overridden label.
5. Check the new status: if the reason is “Not an invoice” or the invoice stopped at the classification step, it continues to be processed (Reading); if the reason is “Invalid on the tax portal” or it stopped at the lookup step, the invoice becomes **Ready**; if it stopped at the reading step, the invoice becomes **Requires manual entry**. Enter the information manually as described in [Review check results and handle stopped invoices](#handle-paused-invoices).
6. After overriding with “Not an invoice,” the system reads the file as an invoice. If it cannot read any information, the invoice may still become **Ready** with **Invoice Information** left blank. Check this section, fill in the fields, and click **Save** before creating a payment request.

### Troubleshooting

- Users can override any invoice they can view; no separate permission is required. See [Invoice access](find-invoice.md#invoice-access).
- The Override button is available only when the invoice is Rejected or Interrupted. For any other status, the action is rejected and the page reloads (“The invoice status just changed. The page has been reloaded.”).

## Related

- [Invoice upload](upload.md) — In Invoice Management, click Upload on the User uploads card, select XML/PDF/image files or a zip file, then click Upload. The system reads each invoice automatically.
