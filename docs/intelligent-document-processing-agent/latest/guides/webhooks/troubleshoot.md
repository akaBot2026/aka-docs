---
title: "Find out why a webhook was not received"
description: "Check the webhook delivery log to see whether a result was sent, how the receiver answered, and why it failed."
id: troubleshoot
sidebar_label: "Find out why a webhook was not received"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Find out why a webhook was not received

**When to use:**

- User's system did not receive a result by webhook
- User wants to see what was sent to their endpoint

The webhook log records every delivery attempt with its request, response and error.

## Ways to do this

- [Inspect webhook deliveries](how-to/inspect-delivery.md) — Find a webhook call in the delivery log and see its request, response, HTTP status and error.

## Steps

[Inspect webhook deliveries](how-to/inspect-delivery.md)

1. Open **Monitoring → Webhooks** (or the **Webhook History** tab of a pipeline).
2. Search by job ID, message ID, URL or error (**Search Job ID, Message ID, URL, or error...**), and filter by **Pipeline**, status and method. Click **Filter**. Leave the status filter on All Statuses to see every attempt.
3. Check the row: **Status**, **Attempt**, **HTTP Status**, **Duration** and **Error**.
4. Open the row's **Actions** menu (⋯) and choose **View** to open **Webhook Call Details** with the **Sent Body (Request)** and **Response Body**.

   ![Webhook Call Details dialog showing Event Type, Status, HTTP status and duration, Request ID, Callback URL, Sent Body (Request) and Response Body](/static/img/scale-xtract/webhooks/call-details.webp)

5. Fix the cause on the receiver side or in the pipeline's webhook settings.

Deliveries cannot be resent from the log. After fixing the cause, new results are delivered normally.

## Notes

- **[Webhook configuration and delivery rules](../../reference/webhooks/webhook-rules.md)**\
  Webhooks use POST, PUT or PATCH to a public http(s) URL, time out after 10 seconds, and are attempted up to 3 times. Only 2xx responses count as success.

## Troubleshooting

### [Inspect webhook deliveries](how-to/inspect-delivery.md)

- No row for a job: the webhook may be disabled, have no Callback URL, or the document may still be waiting for review or was rejected.
- Timeouts: the receiver must answer within 10 seconds with a 2xx status.
