---
title: "Periodic invoice lookup"
description: "Administrators set up Periodic lookup so the system rechecks received invoices on the tax portal, records changes, and notifies users when an invoice is replaced, adjusted, or canceled."
id: periodic-invoice-lookup
sidebar_label: Periodic invoice lookup
sidebar_position: 16
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Periodic invoice lookup

An invoice that was valid when you received it can still be replaced, adjusted, or canceled by the seller later. **Periodic lookup** automatically rechecks received invoices on the tax portal on a cycle, records any changes, and notifies the people using that invoice in a payment request.

> Company names, tax identification numbers, emails, and invoices in the screenshots are sample data. The numbers in the orange circles on the screenshots match the numbers in parentheses in the text next to them.

## Contents

1. [Before you start](#1-before-you-start)
2. [Turn on periodic lookup](#2-turn-on-periodic-lookup)
3. [Choose which invoices to look up](#3-choose-which-invoices-to-look-up)
4. [Which invoices are looked up](#4-which-invoices-are-looked-up)
5. [Track progress and look up now](#5-track-progress-and-look-up-now)
6. [View results on an invoice](#6-view-results-on-an-invoice)
7. [Notifications when an invoice changes](#7-notifications-when-an-invoice-changes)
8. [When the tax portal fails or the quota runs out](#8-when-the-tax-portal-fails-or-the-quota-runs-out)
9. [Complete example](#9-complete-example)
10. [Common errors](#10-common-errors)

---

## 1. Before you start

**Required role:** **Administrator**. Operations users and members cannot open this page.

**Good to know:**

- The configuration applies to the **whole organization**, not to individual users or units.
- The feature is **off** by default.
- Every lookup, including retries, counts toward the tax lookup quota of your current plan.
- Use a computer. The page does not support phones.

**What periodic lookup does and does not do:**

| Does                                                                  | Does not                                                                                               |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Update the tax portal lookup result on the invoice                    | Change the invoice status. A **Ready** invoice that is canceled later still shows **Ready**            |
| Record changes in **Lookup history**                                  | Edit information read from the invoice (number, date, amount…)                                         |
| Notify the creator and current approver of payment requests using it  | Edit, return, or stop the payment request. The person notified decides what to do next                 |

---

## 2. Turn on periodic lookup

1. Go to **Administration › Invoice configuration › Periodic lookup** (1).
2. Turn on the toggle (2). The settings appear below it.

![Periodic lookup page while turned off: (1) Periodic lookup in the Invoice configuration menu, (2) the toggle](/static/img/tra-cuu-dinh-ky-01-mo-trang.png)

3. Adjust the settings as described in [section 3](#3-choose-which-invoices-to-look-up), then click **Save**.

> The toggle has no effect until you click **Save**.

---

## 3. Choose which invoices to look up

![Settings: (1) Cycle, (2) number of recent days, (3) Invoice sources, (4) Tax authority status, (5) Applicable units, (6) Discard unsaved changes, (7) Save](/static/img/tra-cuu-dinh-ky-02-cai-dat.png)

| No. | Setting                                         | Meaning                                                                                                                           | Default     |
| --- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| (1) | **Cycle**                                       | Each invoice is looked up again about once per cycle. **Weekly** = 7 days, **Monthly** = 30 days                                  | Weekly      |
| (2) | **Look up invoices issued in the last … days**  | From 1 to 730 days, based on the issue date. Invoices without an issue date use the received date                                 | 90          |
| (3) | **Invoice sources**                             | Only looks up invoices from the selected sources                                                                                  | All sources |
| (4) | **Tax authority status**                        | **Valid**: Ready invoices. **Invalid**: invoices that were Rejected because the tax portal reported them as invalid               | Valid       |
| (5) | **Applicable units**                            | Leave empty for all units. Selecting a unit also includes its child units                                                         | All units   |
| (6) | **Discard unsaved changes**                     | Returns to the last saved configuration                                                                                           |             |
| (7) | **Save**                                        | Applies the configuration. The message "Invoice source configuration saved" appears                                               |             |

**When changing settings:**

- If you enter a number of days outside 1–730, the system changes it to the nearest limit when you leave the field.
- **Invoice sources** and **Tax authority status** must each keep at least one option. The last remaining option is locked and cannot be cleared.
- Also select **Invalid** if you want to know whether a previously rejected invoice is now valid on the tax portal. The invoice stays Rejected; review and handle it yourself.
- If you leave the page without saving, the system asks "Discard unsaved changes?". Select **Continue editing** to stay.

**Which cycle should you choose?**

| Situation                                                    | Suggestion                                    |
| ------------------------------------------------------------ | --------------------------------------------- |
| You pay quickly and need to detect canceled invoices early   | **Weekly**, 90 days                           |
| Many invoices and a limited lookup quota                     | **Monthly**, with fewer days                  |
| You need to review old invoices before tax finalization      | **Monthly**, with more days (365)             |

To estimate usage: _invoices in scope × number of cycles_. For example, 300 invoices on a weekly cycle use about 1,300 lookups per month; on a monthly cycle, about 300.

---

## 4. Which invoices are looked up

An invoice must have **enough information for a lookup**: the seller's tax identification number, invoice series and template, invoice number, and a total amount greater than 0. Among those, the system looks up:

1. Invoices that match **all** the settings in section 3: number of days, source, status, and unit.
2. **Ready** invoices used in a payment request that is in approval, returned, approved, or paid. These are **always looked up**, even if they fall outside the selected days, sources, or units.

**Not looked up:**

- Invoices that have not been fully read, or that were rejected for another reason (duplicate, wrong buyer…).
- Invoices missing any of the information above.
- Files attached directly to a payment request that are not linked to an invoice in the **Invoices** list.

---

## 5. Track progress and look up now

After you turn on the feature and save, the bottom of the card shows the progress (1) and the **Look up now** button (2).

![Bottom of the Periodic lookup card: (1) progress of 5/6 looked up in this cycle, 1 overdue, (2) Look up now button](/static/img/tra-cuu-dinh-ky-03-tien-do.png)

For example, "5/6 looked up in this cycle · 1 overdue" means that 6 invoices are in scope, 5 were looked up in the past 7 days, and 1 was not. The numbers refresh about every 30 seconds.

**How does the automatic schedule work?** The system does not look up everything at once. It spreads lookups evenly across the cycle, starting with the invoices that have gone longest without one. Overdue invoices are caught up gradually, so a few overdue invoices right after you turn on the feature is normal.

### Look up now

Use this when you do not want to wait for the schedule, for example before a large payment run.

1. Click **Look up now**.
2. A message (1) shows how many invoices were added to the queue.
3. The button changes to **Running: N invoices left** (2) and is locked until the run finishes. You can leave the page; the lookup continues.

![After clicking Look up now: (1) message that 5 invoices were added to the lookup queue, (2) button showing Running: 5 invoices left](/static/img/tra-cuu-dinh-ky-04-dang-chay.png)

**Good to know:**

- Invoices looked up in the past **24 hours** are skipped. That is why the screenshot has 6 invoices in scope but only 5 in the queue.
- **Look up now** uses the **saved** configuration. If you just changed a setting, click **Save** first.
- The speed is limited to avoid overloading the tax portal. By default, each organization looks up at most 10 invoices per minute, and all organizations share one system-wide limit. Your system operator can set a different limit.
- Turning off periodic lookup and clicking **Save** cancels the rest of the queue.

---

## 6. View results on an invoice

Open an invoice from the **Invoices** list, or click its number in [Logs › Tax portal lookup](invoice-logs.md#6-tax-portal-lookup-tab).

![Results on the invoice page: (1) three Tax portal lookup result rows, (2) Last lookup, (3) Lookup history](/static/img/tra-cuu-dinh-ky-05-ket-qua-tren-hoa-don.png)

| No. | Element                      | Content                                                                                                                                       |
| --- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Tax portal lookup result** | The latest result for the seller, invoice, and digital signature                                                                              |
| (2) | **Last lookup**              | The time of the most recent lookup, even if the result did not change                                                                         |
| (3) | **Lookup history**           | The first lookup and every time the result **changed**, with the trigger (On invoice receipt, Periodic, Run now). Newest entries are at the top |

In the screenshot, the sample invoice was received on November 28 with a passing result. The periodic lookup on December 12 found that it had changed from **New invoice** to **Canceled invoice**.

A lookup with no change only updates **Last lookup**; it does not add a line to the history.

---

## 7. Notifications when an invoice changes

![Notifications panel: (1) notification that an invoice's status has changed, (2) View payment request button, (3) administrator notification that the tax portal cannot be reached](/static/img/tra-cuu-dinh-ky-06-thong-bao.png)

### For people using the invoice (1)

**When it is sent:**

- The invoice becomes **replaced**, **adjusted**, or **canceled**.
- The **Seller** or **Digital signature** result changes from **Passed** to **Mismatch**.

**Who receives it:**

| Recipient                  | When the payment request is             | Button in the notification            |
| -------------------------- | --------------------------------------- | ------------------------------------- |
| Payment request creator    | In approval, returned, approved, or paid | **View payment request**             |
| Current approver           | In approval                             | **View payment request to approve**   |

Click the button (2) to open the payment request with the invoice viewer dialog. This dialog is view-only.

Notifications are grouped and sent once an hour, so they can arrive up to about an hour after the lookup. If an invoice is **not used** in any payment request, no one is notified; see the change in **Logs**.

### For administrators (3)

| Notification                                                    | Meaning                                                                                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| "Periodic lookup cannot connect to the tax portal (N invoices)" | N invoices still failed after several retries                                                                             |
| "Periodic lookup is running behind the configured cycle"        | Some invoices have gone more than 1.5 cycles without a new lookup. Reduce the scope or choose a longer cycle              |

Each type is sent at most once a day. Each person can turn each type on or off in their personal notification preferences.

---

## 8. When the tax portal fails or the quota runs out

| Situation                                      | What the system does                                                                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| The tax portal does not respond                | Keeps the old result. Retries after about 5 minutes, 30 minutes, and 2 hours. If it still fails, waits for the next run and notifies administrators |
| Only part of the result fails                  | Updates the part that returned a result and keeps the old result for the part that failed                                                         |
| The plan's tax lookup quota runs out           | Pauses. The **Look up now** queue is kept and resumes automatically when the plan is renewed or upgraded                                          |
| The invoice is edited during the lookup        | Discards that result because it no longer matches the new information                                                                             |

---

## 9. Complete example

**Requirement:** Sample Company wants a weekly lookup of invoices issued in the last 60 days for the Engineering Department, received by email and from the tax portal, and one immediate run before a payment run.

1. Go to **Administration › Invoice configuration › Periodic lookup** and turn on the toggle.
2. **Cycle**: select **Weekly**.
3. **Look up invoices issued in the last**: enter `60`.
4. **Invoice sources**: clear **User upload**, **AkaConnect**, and **AkaPay**. Keep **Email** and **Tax portal**.
5. **Tax authority status**: keep **Valid**.
6. **Applicable units**: select **Engineering Department**.
7. Click **Save** and wait for "Invoice source configuration saved".
8. Check the progress at the bottom of the card to see how many invoices are in scope. The number can be higher than expected because it includes invoices used in other units' payment requests; see [section 4](#4-which-invoices-are-looked-up).
9. Click **Look up now** and wait for the button to return to **Look up now**.
10. **Verify:** open **Logs › Tax portal lookup** and filter **Trigger** = **Run now**. The list only contains invoices that changed; an empty list means this run found no changes.

---

## 10. Common errors

| Symptom                                                                        | Cause and solution                                                                                                                                                                       |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The **Periodic lookup** menu is missing                                        | Your account does not have the Administrator role, or the invoice feature is not enabled for the organization                                                                            |
| **Look up now** is dimmed, with "Turn on and save to look up now." next to it  | The feature is off, or it is on but not **saved** yet                                                                                                                                    |
| "An immediate lookup is already running."                                      | Someone else started one first. Wait for it to finish                                                                                                                                    |
| "Periodic lookup is off. Save the settings and try again."                     | The saved configuration is off; someone else may have just turned it off. Reload the page, turn it on, and **Save**                                                                      |
| "0 invoices added to the lookup queue"                                         | Every invoice in scope was looked up in the past 24 hours, or no invoices are in scope                                                                                                   |
| Progress is 0/0                                                                | No invoices match. Increase the number of days, add sources, clear **Applicable units**, or check that invoices have the information in [section 4](#4-which-invoices-are-looked-up)      |
| The overdue count does not go down                                             | The tax portal is failing, the quota has run out, or there are too many invoices for the allowed speed. Reduce the number of days or switch to **Monthly**                                |
| An invoice was canceled but still shows **Ready**                              | This is by design: periodic lookup does not change the invoice status. See **Lookup history** and handle the related payment request                                                     |
| An invoice changed but no notification arrived                                 | The invoice is not used in any payment request, the hourly send has not happened yet, or the recipient turned off this notification type                                                 |

---

**See also:** [Invoice logs](invoice-logs.md)
