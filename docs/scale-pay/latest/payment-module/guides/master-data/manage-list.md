---
title: "Master data records"
description: "An administrator wants to add or edit a master data record: a supplier, bank, expense type, budget item, or project."
id: manage-list
sidebar_label: Master data
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Master data records

An administrator wants to add or edit a master data record: a supplier, bank, expense type, budget item, or project.

**When to use:**

- An invoice from a new supplier isn't in the system yet.
- You need a new budget item or project before allocating a budget.
- A user wants to create a new project to allocate a budget by project.
- An administrator wants to add or edit an item in shared master data.

There are 14 shared master data catalogs on one screen; 12 are under Configuration → Master Data: currencies, payment methods, invoice types, document types, tax types, payment terms, suppliers, beneficiary accounts, companies, expense types, chart of accounts, and banks. Budget items and Projects are under Budget Management.

## Steps

1. Open the catalog: in the sidebar, go to **Settings** → **Shared Master Data**, then select a catalog (1) (Suppliers, Banks, Expense Types, Beneficiary Accounts, etc.). **Budget Items** and **Projects** are under **Budget Management**.

   ![Supplier catalog: (1) Suppliers under Shared Master Data in the sidebar, (2) Search box, (3) Add supplier button next to the actions dropdown; columns for Name, Tax ID, Phone, Address, and Status](/static/img/supplier-list-payment-module.webp)

2. Use the **Search** box (2) to find an existing record (for Suppliers and Beneficiary Accounts, enter a few characters; Beneficiary Accounts can also be filtered by type).

3. Click **Add …** (3) on the toolbar (for example, **Add supplier**: Name, Tax ID, Address, Phone, Email, and **Add new account** for a beneficiary account; **Add budget item** / **Add project**: Name, Description), or click the pencil icon **Edit record** in the row; then click **Save**.

4. To remove a record from selection lists without deleting it, use **Deactivate** in the row (and **Reactivate** to enable it again). The Invoice document type can't be deactivated.

5. The dropdown next to the Add button contains **Export to Excel**. Depending on the catalog, it may also include **Import from Excel** (employee beneficiary accounts), **Import document types** (Document Types, from a JSON file), and **Sync system data** (system catalogs such as currencies, banks, and tax types).

## Troubleshooting

- Duplicate tax ID, account, or expense type code: see [Duplicate rules for shared master data](#duplicate-rules).

## Duplicate rules

You can't create vendors with duplicate tax IDs, beneficiary accounts with the same account number and bank, or expense types with duplicate codes; the system identifies the existing record.

You can't create a vendor with a duplicate tax ID ("A vendor with tax ID … already exists: …."). You can't create a beneficiary account with the same account number and bank ("Account … at … already exists."; when saving from a request: "This payment contact already exists."). Expense type codes must be unique (case-insensitive, including codes for inactive types) and can't be changed after saving. Adding or editing most master data requires the operator or administrator role (master data pages, including Budget Items and Projects, are available only to these two roles). Requesters can also add beneficiary accounts when creating a request.

## Related

- [Budget allocation](../budget/allocate.md) — In Budget Management → Budget Allocation, select the year, month, unit (and project), click Allocate, then enter amounts by budget item and unit.
