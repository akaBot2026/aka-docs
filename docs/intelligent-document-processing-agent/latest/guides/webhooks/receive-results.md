---
title: "Receive results by webhook"
description: "Each pipeline can send its results to one callback URL."
id: receive-results
sidebar_label: "Receive results by webhook"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Receive results by webhook

Each pipeline can send its results to one callback URL.

**When to use:**

- User wants results pushed to their system instead of polling

## Before you start

- **[Webhook configuration and delivery rules](./overview.md#webhook-rules)** — Webhooks use POST, PUT or PATCH to a public http(s) URL, time out after 10 seconds, and are attempted up to 3 times. Only 2xx responses count as success.

## Steps

1. Open **Settings → Pipelines**, click the pipeline and open the **Webhook** tab.
2. Turn on **Enable Webhook**.  ![Webhook tab of a pipeline: (2) Enable Webhook switch, (3) Callback URL field next to HTTP Method, (4) Add Header button; Result Mapping and Quick Insert placeholders below](/static/img/scale-xtract/webhooks/webhook-tab.webp)
3. Enter the **Callback URL** of your endpoint and choose the **HTTP Method** (POST, PUT or PATCH).
4. Optionally click **Add Header** to add headers, for example a secret token your endpoint checks.
5. Optionally write a **Body (Custom JSON)** using placeholders (**Quick Insert**), and a **Result Mapping (TypeScript)** to reshape the result.
6. Click **Save Webhook**. The toast "Webhook configuration saved." appears.

Through the API, use `PUT jobs/pipelines/{pipelineId}/webhook` instead. Check deliveries in [Inspect webhook deliveries](./troubleshoot.md).

## Related

- [Extract a document through the API](../api/integrate.md#extract-a-document-through-the-api) — Upload a file with the public API, start a job on a published pipeline, and receive the result by webhook or polling.
