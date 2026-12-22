---
title: "APA pipeline"
description: "An administrator wants to bring invoices from an Autonomous Payment Agent pipeline into Invoice Management using an API key, filtered by status in Autonomous Payment Agent."
id: connect-apa
sidebar_label: APA pipeline
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# APA pipeline

An administrator wants to bring invoices from an Autonomous Payment Agent pipeline into Invoice Management using an API key, filtered by status in Autonomous Payment Agent.

**When to use:**

- The company has processed invoices in Autonomous Payment Agent and wants to use them to create payment requests.
- An administrator wants to bring invoices from an Autonomous Payment Agent pipeline into Invoice Management.

**Required permission:** admin

Each Autonomous Payment Agent account is an API key that reads one pipeline; the system checks periodically and receives invoices that match the selected statuses.

## Steps

1. In Autonomous Payment Agent, create an API key under **Organization** → **Integration Access**.
2. Open **Administration** → **Invoice configuration** → **Incoming invoices**.
3. On the **AkaPay account** card, turn on the switch if it is **Disabled**, select the **Sync frequency** (Every 5/15/30 minutes or Every hour; Real time is not available) and **Check on e-Invoice Portal** (this switch determines whether all Autonomous Payment Agent invoices are checked on the e-Invoice Portal), then click **Save changes** at the top of the page.
4. Under **AkaPay account**, click **Add account**. The **Connect AkaPay** dialog opens. In **Receiving unit**, choose where invoices from this pipeline go:
   - Leave it empty (**All units**): invoices go to **Unallocated** and are assigned to a unit manually; see [Invoice allocation](../invoices/allocate-unit.md).
   - Select one unit: invoices received through it go to that unit automatically.
5. On the **Connect using API key** step, paste the **API key**, click **Load pipelines**, and wait for the message "This key can read N pipelines.".
6. On the **Select pipeline** step, select a **Pipeline** (if the key can read only one pipeline, it is selected automatically).
7. On the **Select invoices to receive** step, select statuses in the Extraction, Validation, Reconciliation, Approval, and Accounting groups. **Passed** under Extraction is selected by default. Invoices must match every selected group (any value within a group can match); clear all selections to receive every invoice in the pipeline.
8. On the **Name account** step, keep the default **Account name** (the pipeline name) or change it to distinguish the account, then click **Add** (the dialog does not have a separate connection test step).

## Troubleshooting

- "Autonomous Payment Agent rejected this API key.": Create a new key in Autonomous Payment Agent. "This API key can't read any pipelines.": The key does not have permission to read any pipelines.
- "Could not load pipelines" / "Could not add account": Try again later.
- If an Autonomous Payment Agent invoice has already been extracted successfully, the Autonomous Payment Agent extraction result is used and the invoice is not read again; the Autonomous Payment Agent Validation status does not replace the check on the e-Invoice Portal.
- Autonomous Payment Agent accounts cannot be edited after they are added (the row has only a **Remove** button); to change the key, pipeline, or statuses, remove the account and add it again. Removing an account stops invoices from arriving through that account; invoices already received are retained.

## Notes

- **[Source scope](overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

## Related

- [Source settings](configure.md) — In Administration → Invoice configuration → Incoming invoices, enable/disable each source, configure the format, file size, e-Invoice Portal check, and sync frequency, then click Save changes.
