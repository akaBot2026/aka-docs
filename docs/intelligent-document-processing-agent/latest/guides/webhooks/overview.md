---
title: "Webhooks"
description: "Receive extraction results at your own endpoint and check each delivery."
id: overview
sidebar_label: "Webhooks"
sidebar_position: 1
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Webhooks

Receive extraction results at your own endpoint and check each delivery.

## Pages in this section

- [Receive results by webhook](./receive-results.md) — Each pipeline can send its results to one callback URL.
- [Check webhook deliveries](./troubleshoot.md) — The webhook log records every delivery attempt with its request, response and error.

## Webhook rules

Configuration:

- Callback URL must be http or https, at most 2,048 characters, and must not point to local or private network addresses. On-premises installations can allow private addresses (10.x, 172.16–31.x, 192.168.x, .local, .internal) so an internal system can receive results; loopback and link-local addresses stay blocked.
- HTTP Method: POST, PUT or PATCH.
- Up to 50 headers, each value up to 4,000 characters. Some header names are reserved and duplicates are rejected.
- Body (Custom JSON) must be a JSON object, up to 100,000 bytes. Placeholders such as jobId, fileId, pipelineId, pipelineVersion, status, result, metadata, errorCode, errorMessage, retryCount and completedAt are replaced at delivery time.
- Result Mapping (TypeScript) is optional, up to 10,000 characters, and must return an object or array.

Delivery:

- A webhook is sent when AI processing returns a result or an error. A successful result is sent only after automatic approval or a Confirm in review. Rejected documents are not sent. Test runs never send webhooks.
- Each request times out after 10 seconds. Any response other than 2xx is a failure. Up to 3 attempts are made per delivery.
- Every request carries the headers X-Webhook-Delivery-Id (the same on every retry, so receivers can ignore duplicates), X-Webhook-Event and X-Webhook-Timestamp. Content-Type defaults to application/json.
- Requests are not signed. To let your receiver verify the sender, add your own secret header under Headers.
- If the webhook is disabled or has no Callback URL, nothing is sent.
