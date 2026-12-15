---
title: "Inspect webhook deliveries"
description: "Find a webhook call in the delivery log and see its request, response, HTTP status and error."
id: inspect-delivery
sidebar_label: "Inspect webhook deliveries"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Inspect webhook deliveries

**Required permissions:** `pipeline.view`, `pipeline.webhook.view`

## Before you start

- **[Webhook configuration and delivery rules](../../../reference/webhooks/webhook-rules.md)**\
  Webhooks use POST, PUT or PATCH to a public http(s) URL, time out after 10 seconds, and are attempted up to 3 times. Only 2xx responses count as success.

## Steps

1. Open **Monitoring → Webhooks** (or the **Webhook History** tab of a pipeline).
2. Search by job ID, message ID, URL or error (**Search Job ID, Message ID, URL, or error...**), and filter by **Pipeline**, status and method. Click **Filter**. Leave the status filter on All Statuses to see every attempt.
3. Check the row: **Status**, **Attempt**, **HTTP Status**, **Duration** and **Error**.
4. Open the row's **Actions** menu (⋯) and choose **View** to open **Webhook Call Details** with the **Sent Body (Request)** and **Response Body**.

   ![Webhook Call Details dialog showing Event Type, Status, HTTP status and duration, Request ID, Callback URL, Sent Body (Request) and Response Body](/static/img/scale-xtract/webhooks/call-details.webp)

5. Fix the cause on the receiver side or in the pipeline's webhook settings.

Deliveries cannot be resent from the log. After fixing the cause, new results are delivered normally.

## Troubleshooting

- No row for a job: the webhook may be disabled, have no Callback URL, or the document may still be waiting for review or was rejected.
- Timeouts: the receiver must answer within 10 seconds with a 2xx status.

## Used in these guides

- [Find out why a webhook was not received](../troubleshoot.md) — Check the webhook delivery log to see whether a result was sent, how the receiver answered, and why it failed.
- [Configure the pipeline webhook](configure.md) — Set the callback URL, method, headers and body that Intelligent Document Processing Agent uses to send a pipeline's results to your system.
