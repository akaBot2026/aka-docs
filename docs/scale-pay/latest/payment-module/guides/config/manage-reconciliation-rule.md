---
title: "Shared reconciliation rules"
description: "Administrators can create or edit a document reconciliation rule once and use it across multiple request types."
id: manage-reconciliation-rule
sidebar_label: Shared reconciliation rules
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Shared reconciliation rules

Administrators can create or edit a document reconciliation rule once and use it across multiple request types.

**When to use:**

- You want to change how documents are checked for all request types at once.
- You want to reuse a reconciliation rule across multiple request types.

Shared rules are stored in a library: edit a rule once to apply the change to every linked request type.

## Steps

1. In the sidebar, under **Settings**, open **Shared rules** (1) (available to operators and administrators on desktop only; the table shows Code, Name, In use = number of request types, and Status; search using the **Search** field, and turn on **Show archived rules** to include archived rules).

   ![Shared rules page: (1) Shared rules in the sidebar, the Search field, the Show archived rules toggle, and (2) the Add shared rule button; table columns Code, Name, In use, Status](/static/img/reconciliation-rule-list-payment-module.webp)

2. Click **Add shared rule** (2), or click **Edit shared rule** in a rule's row.

3. Enter **Code** (only when creating a rule; a suggestion is provided), **Name**, and **Check instructions** (3). Type `@` in the instructions field to insert a variable from a document or request (for example, "The seller's tax code `{{doc.invoice.sellerTaxCode}}` must match the supplier's tax code `{{input.supplierTaxCode}}`.").

   ![Add shared rule dialog: (3) the Code (suggested value rule-01), Name, and Check instructions fields with a prompt to type @, and (4) the Save button](/static/img/reconciliation-rule-dialog.webp)

4. Click **Save** (4). If the rule is in use, a dialog lists the affected request types; click **Save and apply**.

5. To stop using a rule, click **Archive** in its row (you'll be asked to confirm if the rule is in use); click **Restore** to use it again. The menu next to **Add shared rule** contains **Export JSON** and **Import JSON** for transferring rules between environments.

6. To use a rule in a request type: open the type in [Set up and publish a request type](publish-request-type.md#publish-a-request-type) → **Request workflow** tab → Expense report step → **Reconciliation** section (turn on **Enable reconciliation** if it's not already enabled) → **Add shared rule**; select the rule, click **Add N rules**, then publish. You can move an individual rule to the Shared rules list by clicking **Convert to shared**.

## Troubleshooting

- Saving is rejected (duplicate code or name, invalid variable, or another user has just edited the rule): see [Shared rule saving requirements](#shared-rule-requirements).

## Shared rule requirements

Code must be 1–32 characters (letters, numbers, _, . or -) and cannot be changed after creation; codes and names must be unique; instructions must use existing variables; edits apply immediately to all linked request types.

- Only operators and administrators can manage shared rules.
- **Code**: 1–32 characters, using only letters, numbers, `_`, `.`, and `-`; the next code is suggested automatically; the code cannot be changed after creation; codes for archived rules are still considered used ("Rule code … has already been used.").
- **Name** must be unique among other shared rules, including archived rules ("Rule name … has already been used."); when renaming, it must not match a rule specific to a linked request type ("Name … matches a rule specific to: …").
- **Name** and **Validation instructions** are required; instructions must use at least one `{{input.…}}` or `{{doc.…}}` variable; the document type and fields mentioned must be included in the Document Types list.
- If two people edit the same rule, the later save fails ("Rule … was edited by someone else. Reload and try again.").
- Changes to a rule in use apply immediately to all linked request types (a confirmation dialog asks "Save and apply"). If a rule in use is archived, those request types will still reconcile according to the rule, but cannot be published until the link is removed (see [Publishing conditions](publish-request-type.md#publishing-conditions)).
- When importing a JSON file, rules are matched by code (existing rules are updated, including archived rules; rules with new codes are created). The entire file is rejected if it contains two rules with the same code or name, a name that already belongs to another code in the library ("Rule name … is already used by code …"), invalid instructions, or is not a valid export ("The file is not a valid shared rule export.").
