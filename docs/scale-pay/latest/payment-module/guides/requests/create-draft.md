---
title: "Creating a request"
description: "The user wants to create a new payment request and save it as a draft."
id: create-draft
sidebar_label: Creating a request
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Creating a request

The user wants to create a new payment request and save it as a draft.

**When to use:**

- The user needs to pay an expense and wants to create a request.

**On this page:**

- [Start a request](#start-a-request)
- [Fill in a request](#fill-in-a-request)

## Start a request

Click Create Payment Request, complete the Overview step, then click Continue to go to Expense Breakdown.

Start a new request from scratch, then enter the request details, expenses, and payment method. Alternatively, select invoices in Invoice Management and click [Create Payment Request](../invoices/create-request.md) (each invoice becomes a prefilled expense), or ask the AI assistant to help ([Create a request with the assistant](../assistant/create-draft.md)).

### Steps

1. Click **Create Payment Request** at the top of the page to open the default request type. Click the arrow next to it to open the list of enabled request types and find and select one (sample data: Payment, Advance, Reimbursement, Prepayment, Other Payment; the actual list is configured by an administrator). A draft is created immediately.

   ![My Requests page header: (1) Create Payment Request button and the request type list opened from the adjacent arrow (Payment, Advance, Reimbursement, Prepayment, Other Payment)](/static/img/start-draft-button-payment-module.webp)

2. In the **1 Overview** step, enter the **Request Purpose** (2). Check the **Requester** (you), **Approval Unit** (your unit), **Payee** (pre-filled), and other fields, such as Request Date, Document Number, Company, Budget Period, Payment Deadline, and Request Description. The Approval Unit is also the default Cost Center for expense lines.

   ![Step 1 Overview of the draft: (2) Request Purpose field; Requester, Approval Unit, Budget Period, and Payee are pre-filled; (3) Continue button](/static/img/start-draft-overview-payment-module.webp)

3. Click **Continue** (3) to go to the **2 Expense Breakdown** step.

### Result

**Draft request created** — A request is in Draft status in the creation flow and already has a document number.

**Check:** The "Create Payment Request" page displays a document number (for example, TT.19102026.00001) and a "Draft" label in the top-right corner of the Creation Flow bar.

A draft request is created as soon as you open the Create Payment Request page; until you submit it, it remains in Draft status.

## Fill in a request

After opening a new request, add expenses in Expense Details, fill in the payment information, and continue to the Review step.

### Steps

1. At step **2 Expense Details**, click **Add expense** to add a row manually, or click the arrow next to it to choose an option: [Add an expense from an invoice](add-invoice-expense.md), [Import a document bundle as expense rows](import-bundle.md), [Apply allocations to all expenses](apply-expense-defaults.md). You can also attach documents to the entire request using [Attach shared docs](add-documents.md).

   ![Step 2 Expense Details: (1) Add expense button and the adjacent arrow menu with Add from invoice, Import document bundle, Bulk reconciliation, Apply to all expenses, and Check budget](/static/img/create-draft-expenses-payment-module.webp)

2. For a manually added row, enter **Expense description** and **Total amount**. Expand the row to check the **Allocation** section: **Budget item** (pre-filled with the first row's item or the first active item), **Cost center** (pre-filled based on the Approving unit), **Project** (only when the budget is managed by project), and Employee. Attach an invoice using **Attach invoice**.

3. Click **Continue**. The draft is saved automatically as you make changes (the label next to the request type changes from "Saving..." to "Saved").

4. At step **3 Payment**, select a **Payment method** (4) from the methods allowed for the request type (Bank transfer, Cash, or Offset; Bank transfer is selected by default).

   ![Step 3 Payment: (4) Payment method field, (5) Fill from expense details button on the Beneficiaries table, (6) Beneficiaries total row and Continue button](/static/img/create-draft-payment-payment-module.webp)

5. Fill in the **Beneficiaries** table: click **Fill from expense details** (5) to automatically create a row for each recipient listed in the expenses, or click **Add beneficiary**. Click the book icon at the start of a row to select an account saved in the payment contacts. Bank transfers require an Account number, Recipient name, Bank name, and Amount; Cash and Offset require a Recipient name, ID/citizen ID number, and Amount.

6. Check that **Beneficiaries total** matches **Total expenses**, then click **Continue** (6).

7. At step **4 Review** (labeled "Ready to submit"), review the **Checks** section (each expense and its required documents), the "Payment request form" preview, and the **Document package**. If the request type supports reconciliation, this step automatically reconciles expenses with files that have not been reconciled or have changed. You can **Generate report** or **Upload revised version** if the request type uses an Excel report. Submit the request from [Submit a request](submit.md).

### Result

**Ready to submit** — On the Review step, the request shows the "Ready to submit" status, with no blocking checks remaining.

**Check:** Open the request on the **Review** step (step 4): the label in the top-right corner of the Creation Workflow bar reads "Ready to submit," and the "Submit Request" button is enabled (the message "Some checks are still unresolved." is not shown).

![Creation Workflow bar on step 4, Review: all four steps are complete and the Ready to submit label is displayed](/static/img/draft-ready.webp)

All steps are valid: the request includes expenses, the beneficiary matches the total expenses, all required supporting documents are attached, and (for reconciliation requests) reconciliation is complete.

### Troubleshooting

- Message: "Please fix the highlighted fields before continuing." See [Requirements for continuing through the request creation workflow](#step-validation).
- Row message: "This invoice is already on row …": an invoice can only be paid once; remove the duplicate invoice.

## Step validation

Each step in the creation flow has required fields. If any are missing, clicking Continue displays “Please fix the fields marked below.”

Required fields depend on the request type configuration. The example below uses the “Payment” request type with sample data.

- **Step 1: Overview**: Purpose, Requester, Approver, and Payee are required.
- **Step 2: Expense report**: At least one expense line is required. Each line must include an Expense description, Total amount, Budget item, Cost center, and—if the budget is project-based—a Project. Lines with an invoice must also include Invoice type, Invoice number, Tax type, and Total amount payable. An invoice cannot appear on two lines (“This invoice is already on line …”). Missing required documents (“Missing required documents: …”) or an unmet mandatory reconciliation rule also blocks Continue. Reconciliation in progress does not block this step; it only blocks submission. For request types that split an expense across multiple allocation lines, each allocation line must include a budget item and cost center (and a project if required), an amount greater than 0, and a unique combination of fields. The total of the allocation lines must equal the expense amount.
- **Step 3: Payment**: Payment method and at least one beneficiary are required. For bank transfers, Account number, Recipient name, Bank name, and Amount are required. For methods that do not use a bank account (Cash, Accounts payable offset), Recipient name, ID number, and Amount are required. The beneficiary total must equal the total expenses. If it does not, step 3 displays “The total beneficiary amount must equal the total expenses.” and the **Submit request** button on step 4 is disabled for the same reason.
- **Step 4: Review** is available only when step 3 is valid. Once all requirements are met, the status label displays “Ready to submit.” For submission requirements, see [Submission requirements](submit.md#submission-requirements).

## Related

- [Cloning requests](clone-request.md) — In My Requests, click the copy icon (Duplicate) on a row to create a new draft from an existing request, especially one that was rejected.
