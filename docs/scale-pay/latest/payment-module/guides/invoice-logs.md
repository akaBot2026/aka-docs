---
title: "Invoice logs"
description: "Administrators check whether invoice sources are syncing normally, handle failed syncs, and track changes in tax portal lookup results."
id: invoice-logs
sidebar_label: Invoice logs
sidebar_position: 17
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Invoice logs

The **Logs** page answers two questions: are your invoice sources bringing in invoices normally, and which invoices have had a change in their tax portal lookup result.

> Company names, tax identification numbers, emails, and invoices in the screenshots are sample data. The numbers in the orange circles on the screenshots match the numbers in parentheses in the text next to them.

## Contents

1. [Before you start](#1-before-you-start)
2. [Open the Logs page](#2-open-the-logs-page)
3. [Source sync tab](#3-source-sync-tab)
4. [Filter the sync log](#4-filter-the-sync-log)
5. [Find and fix a failed sync](#5-find-and-fix-a-failed-sync)
6. [Tax portal lookup tab](#6-tax-portal-lookup-tab)
7. [Set how long logs are kept](#7-set-how-long-logs-are-kept)
8. [Complete example](#8-complete-example)
9. [Common errors](#9-common-errors)

---

## 1. Before you start

**Required role:** **Administrator**. The logs show data for the **whole organization**, across all units.

**Good to know:**

- The page is view-only. Add sources or fix sign-ins in **Administration › Invoice configuration › Incoming invoices**. The **Sync now** button is on each source card on the **Invoices** page.
- Use a computer. A wider screen is easier because the table has many columns.
- Times are shown in the organization's time zone.

---

## 2. Open the Logs page

Go to **Administration › Invoice configuration › Logs** (1).

![Logs page: (1) Logs in the Invoice configuration menu, (2) Source sync tab, (3) Tax portal lookup tab, (4) Log settings button](/static/img/nhat-ky-hoa-don-01-mo-nhat-ky.png)

| No. | Element               | Use it to                                                                                                 |
| --- | --------------------- | --------------------------------------------------------------------------------------------------------- |
| (2) | **Source sync**       | See each time the system fetched invoices from email, the tax portal, AkaConnect, or AkaPay               |
| (3) | **Tax portal lookup** | See the first lookup of each invoice and every time the result changed                                    |
| (4) | **Log settings**      | Choose how many days to keep the sync log; see [section 7](#7-set-how-long-logs-are-kept)                 |

If the screen is too narrow for every column, scroll the table sideways to see **Duration** and **Error**.

---

## 3. Source sync tab

Each row is one **finished** sync, newest first. A sync that is still running does not appear yet.

![Source sync table: (1) Finished, (2) Account, (3) Status, (4) Found / received / skipped / failed, (5) Duration, (6) Error](/static/img/nhat-ky-hoa-don-03-bang-dong-bo.png)

| No. | Column                                  | Content                                                                             |
| --- | --------------------------------------- | ----------------------------------------------------------------------------------- |
| (1) | **Finished**                            | When the sync finished                                                              |
|     | **Source**                              | Email, Tax portal, AkaConnect, or AkaPay                                            |
| (2) | **Account**                             | The mailbox, tax identification number, or connected account that ran               |
|     | **Unit**                                | The unit linked to the account. Empty when the account is not linked to one unit    |
| (3) | **Status**                              | The overall result; see the table below                                             |
| (4) | **Found / received / skipped / failed** | Four numbers, in the same order as the column name                                  |
| (5) | **Duration**                            | Running time, for example `47s` or `1m 40s`                                         |
| (6) | **Error**                               | The reason for the error. Long text is cut off; hover over it to read it in full    |

### Status

| Status                           | Meaning                                                                               | What to do                                                                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Success** (green)              | Finished with no failed files                                                         | Nothing                                                                                                                                                     |
| **Partial success** (yellow)     | Finished, but some files could not be fetched                                         | Read the **Error** column and check the file at the source. If it is urgent, upload the invoice manually                                                    |
| **Sign-in failed** (red)         | The source rejected the account: wrong password, or expired access or code            | Sign in again in **Incoming invoices**. For **Email** and **Tax portal**, the system **stops running this account automatically** until you fix it          |
| **Could not connect** (red)      | The source did not respond, or there was a network error                              | Usually resolves itself: the system retries on the next run. If it keeps happening, check the source                                                        |

### The four numbers

The numbers count **files**. For email, that means attachments; an email skipped as a whole counts as one.

| Number       | Meaning                                                                             |
| ------------ | ----------------------------------------------------------------------------------- |
| **Found**    | Total files processed, equal to received + skipped + failed                         |
| **Received** | Sent to the **Invoices** list for reading                                           |
| **Skipped**  | Already received, or not a file type to fetch. Yellow when greater than 0           |
| **Failed**   | Could not be downloaded. Red when greater than 0                                    |

Example from the screenshot: `6 / 4 / 1 / 1` means 6 files found, 4 received, 1 skipped, and 1 failed.

- `0 / 0 / 0 / 0` is normal: there were no new invoices in that run.
- A `—` means the run has no figures, usually because it stopped before reading any file.
- **Received** does not guarantee a usable invoice: the system still checks for duplicates, reads the content, and validates it afterward. See the final result in the **Invoices** list.
- A run that fetches a lot of data can be split into several consecutive rows.

---

## 4. Filter the sync log

![Filter bar: (1) Source, (2) Account, (3) Status, (4) Unit, (5) finished date range, (6) reload](/static/img/nhat-ky-hoa-don-02-bo-loc.png)

| No. | Filter       | Notes                                                                                                                                  |
| --- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Source**   | Selecting a different source clears the **Account** selection                                                                          |
| (2) | **Account**  | Only lists accounts that have synced before, including deleted ones. When a **Source** is selected, only that source's accounts appear |
| (3) | **Status**   | Filters by the four statuses in [section 3](#status)                                                                                   |
| (4) | **Unit**     | Filters by the unit linked to the account                                                                                              |
| (5) | **Finished** | Range of finish dates                                                                                                                  |
| (6) | Reload       | Gets the latest data and keeps the filters                                                                                             |

Filters are combined. **Clear filters** appears when at least one filter is on.

> Filters are stored in the page address. Copy the address and send it to another administrator so they open exactly the list you are viewing.

---

## 5. Find and fix a failed sync

Situation: an accountant reports that no invoices sent by email have appeared for several days.

1. Set **Source** to **Email** (1).
2. Set **Status** to **Sign-in failed** (2).
3. Look at the newest row (3) and hover over the **Error** column (4) to read the full reason.

![Filter results: (1) Email source, (2) Sign-in failed status, (3) status of the newest row, (4) reason for the error](/static/img/nhat-ky-hoa-don-04-tim-loi-dang-nhap.png)

4. Go to **Administration › Invoice configuration › Incoming invoices**, open the **Email** source, and sign in to that mailbox again.
5. Open the **Invoices** page and click **Sync now** on the **Email** source card instead of waiting for the schedule.
6. Return to **Logs** and click reload. The newest row for the mailbox should be **Success**.

No **Sign-in failed** rows? Try the **Could not connect** status. If every row is **Success** with 0 received, the source is working; check whether the invoices were actually sent to that mailbox.

---

## 6. Tax portal lookup tab

This tab records the **first lookup** of each invoice and **every time the result changed**. A lookup with the same result as the previous one does not appear here.

![Tax portal lookup tab: (1) search by invoice number, (2) Trigger filter, (3) Time filter, (4) invoice number that opens the details page, (5) change from New invoice to Replaced invoice](/static/img/nhat-ky-hoa-don-05-tab-tra-cuu.png)

| No. | Element                      | Notes                                                                                                                   |
| --- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| (1) | **Search by invoice number** | Part of the number is enough, for example `004`                                                                         |
| (2) | **Trigger**                  | Why the lookup ran; see the table below                                                                                 |
| (3) | **Time**                     | Range of lookup dates                                                                                                   |
| (4) | **Invoice number**           | Click to open the invoice at its lookup results. The small line below shows the invoice template and series             |
| (5) | **Change**                   | Previous result → new result                                                                                            |

**Trigger:**

| Value                  | Meaning                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| **On invoice receipt** | Looked up when the invoice first entered the system                                        |
| **Periodic**           | On the [Periodic lookup](periodic-invoice-lookup.md) schedule                              |
| **Run now**            | An administrator clicked [Look up now](periodic-invoice-lookup.md#look-up-now)             |

**How to read the Change column:**

- A line with a single value, such as "Invoice: New invoice", is the first lookup.
- A line with an arrow, such as "Invoice: New invoice → Replaced invoice", is a change.
- A line name (Invoice, Seller, Digital signature) in **red** is an unfavorable change that needs attention: the invoice was replaced, adjusted, or canceled, or the seller or digital signature went from **Passed** to **Mismatch**.

| Line                  | Possible values                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Invoice**           | New invoice, Replacement invoice, Adjustment invoice, Replaced invoice, Adjusted invoice, Canceled invoice       |
| **Seller**            | Passed, Partially matched, Mismatch, Unable to check                                                             |
| **Digital signature** | Passed, Partially matched, Mismatch, Unable to check                                                             |

> A **Replacement invoice** is the new invoice issued to replace another one. A **Replaced invoice** is the old invoice that another invoice has replaced.

---

## 7. Set how long logs are kept

1. Click **Log settings** in the top-right corner of the page.
2. Enter the number of days in **Keep sync log (days)** (1), from 7 to 365. The default is 90.
3. Click **Save** (2). The button is available only after the value changes.

![Log settings dialog: (1) Keep sync log (days) field with 180 entered, (2) Save button](/static/img/nhat-ky-hoa-don-06-cai-dat-nhat-ky.png)

**Good to know:**

- This applies only to the **Source sync** tab. The history in the **Tax portal lookup** tab is not deleted by this setting.
- Entries older than the selected number of days are deleted once a day and **cannot be recovered**. Before reducing the number, make sure you no longer need the old logs.
- Increasing the number does not bring back deleted entries.
- Deleting logs does not affect invoices already received.
- If you enter a value outside 7–365, the system changes it to the nearest limit.

---

## 8. Complete example

**Requirement:** at the start of each week, the administrator of Sample Company quickly checks the invoice sources and any invoices that had problems in the past week.

1. Go to **Administration › Invoice configuration › Logs**, **Source sync** tab.
2. Set the **Finished** range to the past 7 days.
3. Filter **Status** = **Sign-in failed**. Handle any rows as described in [section 5](#5-find-and-fix-a-failed-sync).
4. Change **Status** to **Could not connect**. A few scattered rows are normal. If the same account fails repeatedly, check that source.
5. Change **Status** to **Partial success**. Read the **Error** column, get the failed files, and upload them manually if needed.
6. Switch to the **Tax portal lookup** tab, set **Time** to the past 7 days and **Trigger** = **Periodic**.
7. Look for lines with a red name. Click the invoice number to see the details, and tell the person responsible.
8. **Expected result:** the latest run of every account is **Success**, and someone is handling each invoice with an unfavorable change.

---

## 9. Common errors

| Symptom                                                                    | Cause and solution                                                                                                                                                                             |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The **Logs** menu is missing                                               | Your account does not have the Administrator role, or the invoice feature is not enabled for the organization                                                                                  |
| "No syncs yet"                                                             | No source is connected, the source has not reached its scheduled time, or the filters are too narrow. Click **Clear filters**, then check **Incoming invoices**                                |
| "No lookups yet"                                                           | No invoice has been looked up, or the filters are too narrow                                                                                                                                   |
| "Could not load logs"                                                      | Check your network connection and reload                                                                                                                                                       |
| You just clicked sync but there is no new row                              | A running sync does not appear yet. Wait for it to finish, then click reload                                                                                                                   |
| An Email or Tax portal account no longer gets new rows                     | Its last run may be **Sign-in failed**, and the system is waiting for you to sign in again. The plan may also have run out of its invoice or storage quota, which pauses the sources            |
| Many files were received but the **Invoices** list has fewer               | Some files duplicate existing invoices or are still being read                                                                                                                                 |
| An immediate lookup finished but **Tax portal lookup** has no new row      | The result did not change, so nothing was recorded. Check **Last lookup** on the invoice to confirm                                                                                            |
| Old sync logs are gone                                                     | They passed the retention period and cannot be recovered. Increase the number of days to keep logs longer from now on                                                                          |

---

**See also:** [Periodic invoice lookup](periodic-invoice-lookup.md)
