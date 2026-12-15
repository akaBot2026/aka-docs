---
title: "Webhook configuration and delivery rules"
description: "Webhooks use POST, PUT or PATCH to a public http(s) URL, time out after 10 seconds, and are attempted up to 3 times. Only 2xx responses count as success."
id: webhook-rules
sidebar_label: "Webhook configuration and delivery rules"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Webhook configuration and delivery rules

**Requirement level:** Note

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

## Used in these guides

- [Configure the pipeline webhook](../../guides/webhooks/how-to/configure.md) — Set the callback URL, method, headers and body that Intelligent Document Processing Agent uses to send a pipeline's results to your system.
- [Inspect webhook deliveries](../../guides/webhooks/how-to/inspect-delivery.md) — Find a webhook call in the delivery log and see its request, response, HTTP status and error.
