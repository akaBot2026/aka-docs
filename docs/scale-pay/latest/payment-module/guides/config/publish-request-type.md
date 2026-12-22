---
title: "Publish & restore request types"
description: "Administrators can create or update a request type and make it available for use."
id: publish-request-type
sidebar_label: Publish & restore request types
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Publish & restore request types

Administrators can create or update a request type and make it available for use.

**When to use:**

- An administrator wants to change the approval flow for a request type.
- An administrator wants to create or update a request type.
- A release breaks the approval workflow and you need to revert to the previous version.
- An administrator wants to revert to an earlier published version.

**On this page:**

- [Publish a request type](#publish-a-request-type)
- [Restore a version](#restore-a-version)

## Publish a request type

Open a request type, edit its tabs, and click Save and then Publish. If publishing fails, a list of issues to fix is displayed.

Set the name, approval flow, and behavior of the request type, then publish a new version.

### Steps

1. In the sidebar, under **Configuration**, open **Request Types** (1).

   ![Request Types page: (1) Request Types in the sidebar, (2) Add Request Type button next to Import from JSON; table with Code, Name, Type, Step Count, Usage, Default, Version columns and a pencil icon for editing](/static/img/request-type-list-payment-module.webp)

2. Click a request type to edit it, or click **Add Request Type** (2) (or **Import from JSON**) to create one; click **Duplicate** to copy an existing request type.

3. In the **Settings** tab (tab bar, 3), edit Identity (Code and Name are required), Usage Scope, and Behavior (payment method, payee, Budget Check, Require Approval Signature, Completion Commitment, and the Excel Expense Breakdown template). The **Type** field cannot be changed after a request has been created for the request type ("The type cannot be changed after a request has been created.").

   ![Edit request type TT · Payment page: Published v1 label, History button, (8) Publish button; (3) tab bar with Settings, Request Flow, Approval Flow, Payment Request Form; Settings tab open to Identity](/static/img/request-type-editor-payment-module.webp)

4. In the **Request Flow** tab (tab bar, 3), open each requester step (Overview, Expense Breakdown, Payment, Review) to edit it. The Expense Breakdown step has field groups, a "Required Documents" section (each document type has a **Required** checkbox; documents required by a reconciliation rule are always required), and a **Reconciliation** section with the **Enable Reconciliation** toggle, **Add Rule**, **Add Shared Rule**, and **Copy from Request Type** buttons (shared rules: [Edit shared rules](manage-reconciliation-rule.md)).

5. In the **Approval Flow** tab (tab bar, 3), arrange the steps (each step is assigned to an approval group and must have a name); you can also click **Copy from…** to copy from another request type. Under **Advanced Settings** for a step, enable **Skip when the approver is the requester** or **Adjust Budget Allocation** (the approver for that step can edit the allocation; see [Allocation in approval](../approvals/adjust-allocation.md)).

6. In the **Payment Request Form** tab (tab bar, 3), design the printed form. This tab has its own **Save** button for the layout.

7. Click **Save** at the top of the page to save your current edits as a draft (the page displays "Unpublished changes" when the draft differs from the published version). **Discard Changes** reverts the request type to its latest published version and cannot be undone.

8. Click **Publish** (8) and confirm "Publish this request type?": the draft becomes the version used for new requests, while in-progress requests continue using the previous version. On success, "Published vN." is displayed. Otherwise, "Unable to publish this request type." appears with a list of issues, each identifying the tab that needs to be fixed.

### Troubleshooting

- Publishing is rejected: see [Request type publishing requirements](#publishing-conditions); no version is saved. To revert to an older version, see [Restore a version](#restore-a-version).

## Restore a version

An administrator wants to restore a request type configuration from a previously published version.

Restore the configuration after a change causes an issue.

### Steps

1. In **Configuration** → **Request types**, open the request type you want to restore.

2. Click **History** in the upper-right corner. The "Version history" panel lists published versions (v16, v15, …), along with the publisher and publication time.

   ![Version history panel: each published version shows its version number, publication time, and publisher, with the (3) Restore button](/static/img/request-type-history.webp)

3. Click **Restore** (3) on the version you want to revert to. This loads that version's content into the draft (replacing any unsaved edits) and displays "Version N restored. Save and publish to apply." No version is created yet.

4. Review the tabs, click **Save**, then click **Publish** (and confirm) to make the restored version the new version used for newly created requests.

### Troubleshooting

- "Could not load this version. Try again.": The version failed to load, and the draft remains unchanged.
- Publishing again still requires passing validation: see [Request type publishing requirements](#publishing-conditions). To discard only unpublished edits, use **Discard changes**.

## Publishing conditions

Publishing fails and displays a list of issues grouped by tab (Settings, Request Flow, Approval Flow). Publishing a request type with no changes does not create a new version.

Validation only runs when you click Publish; the editor does not show errors beforehand. If publishing fails, the page displays "This request type cannot be published." and no version is recorded. The main issue categories are:

- **Settings**: Code and Name cannot be empty; the code must be unique across request types; the Document Number Format must contain `{NNNNN}` ("The document number format must contain `{NNNNN}` so that each request has a unique number.").
- **Approval Flow**: At least one step is required; each step must have a name and a unique code; the group or assignee-selection field must still exist; additional fields for a step must have a name and options or a list; conditions must have complete clauses and at least one branch; no steps can follow an end step.
- **Request Flow**: Required documents must have a name, be unique, and have a document type selected; if invoice lookup is enabled, the document set must include an invoice; reconciliation rules must have unique names, and their instructions must use at least one valid variable; any document required by a rule must be a required document (the system marks it as required automatically when publishing); archived or deleted shared rules must be unlinked; no system fields can be missing, and field codes must be unique; dependent fields must reference an existing field or budget setting; repeatable items must include a budget line item field and a cost center.

When reconciliation runs through Autonomous Payment Agent, additional limits apply: 2 to 6 document types, at least one required rule, and no more than 20 rules. Publishing with no changes from the latest version does not create a new version; the existing version is retained.

## Related

- [Approval groups](../admin/manage-approval-group.md) — In Approval Groups, click Add Approval Group, then add or remove members.
