---
title: "Submitting requests"
description: "The creator has finished filling out the request and wants to submit it for approval."
id: submit
sidebar_label: Submitting requests
sidebar_position: 8
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Submitting requests

The creator has finished filling out the request and wants to submit it for approval.

**When to use:**

- The user has finished drafting the request and wants to submit it.

Move the request from draft into the approval workflow.

## Before you start

- **[Step validation](create-draft.md#step-validation)** — Each step in the creation workflow has required fields. If they are incomplete, clicking Continue displays "Please fix the highlighted fields."
- **Draft request is ready to submit.** If not, see [Start a request](create-draft.md#start-a-request) and [Fill in a request](create-draft.md#fill-in-a-request).

## Steps

1. Open the draft request at **4 Review** and check that its status is "Ready to submit" (1). If it isn't ready, the page displays "There are unresolved checks."

   ![Step 4 Review: (1) Ready to submit label, (2) Checks section for each expense, (3) Submit request button](/static/img/submit-review-payment-module.webp)

2. Review the **Checks** section (2) and resolve all blocking issues, such as missing required supporting documents ("Missing required supporting documents: …"), incomplete reconciliation ("Not reconciled. Attach supporting documents and reconcile.") or reconciliation in progress ("Reconciliation in progress. Submit when reconciliation is complete.").

3. Click **Submit request** (3).

4. The system rechecks the requirements, links the request to invoices from Invoice Management, sets the "Committed completion date" according to the work schedule, opens the first approval step, notifies the approver, and seals the payment form.

5. The page displays "Request submitted" and opens the request details page, where you can download the sealed document package. If the request type has an auto-approval or auto-rejection branch, the request may be approved or rejected as soon as it's submitted.

## Troubleshooting

- If "Unable to submit request" is displayed or submission is blocked, see [Request submission requirements](#submission-requirements). A second submission attempt is rejected because the request is no longer a draft.

## Submission requirements

You cannot submit if the form is incomplete, an invoice is duplicated, a required document is missing, reconciliation is incomplete, or the budget is exceeded (at the Block level).

The server returns a specific error code; the interface applies the same rules in the Review step.

- **Form** (API error code `FORM_INCOMPLETE`): a required answer is missing (including the Chargeable Project when the budget is project-based), there are no expenses or beneficiaries, a multi-line allocation does not match the amount, or the same invoice is used on two expense lines.
- **Documents** (API error code `BUNDLE_INCOMPLETE`): a required document is missing or a required reconciliation rule has not been met; for request types that require reconciliation, an expense that has never been reconciled (or has no file), is being reconciled, failed reconciliation, or was edited after the last reconciliation (the previous result is ignored) will also block submission. An invoice from Invoice Management counts as attached to the invoice document item.
- **Budget** (API error code `BUDGET_OVERRUN`): submission is blocked only when Budget Check for the request type is set to **Block**; **Warning** only displays a dialog with the "Submit anyway" button.
- **Advance settlement** (API error code `CLAIM_EXCEEDS_ADVANCE`): the settlement amount exceeds the remaining advance amount.
- **Disabled request type** (API error code `REQUEST_TYPE_DISABLED`): new requests cannot be submitted for a disabled request type.
- **Total amount**: the total for beneficiaries must equal the total expenses; the interface disables **Submit request** and displays "The total beneficiary amount must equal the total expenses."
- **When saving a draft**: an expense can have only one invoice (API error code `MULTIPLE_INVOICES`), and an invoice cannot be a shared document (API error code `SHARED_INVOICE`).

Only the creator can submit, either from a draft or a returned request.

## Related

- [Requests from invoices](../invoices/create-request.md) — Select the Ready invoices in Invoice Management, click Create Payment Request, choose a Request Type, and click Create Payment Request. Each invoice becomes an expense in the draft.
