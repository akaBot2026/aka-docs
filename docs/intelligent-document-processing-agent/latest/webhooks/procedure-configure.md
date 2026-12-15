---
title: "Configure the pipeline webhook"
description: "Set the callback URL, method, headers and body that Intelligent Document Processing Agent uses to send a pipeline's results to your system."
sidebar_position: 200
---

:::note Required permissions

`pipeline.webhook.manage`

:::

## Steps

1. Open **Settings → Pipelines**, click the pipeline and open the **Webhook** tab.
2. Turn on **Enable Webhook**.

   ![Webhook tab of a pipeline: (2) Enable Webhook switch, (3) Callback URL field next to HTTP Method, (4) Add Header button; Result Mapping and Quick Insert placeholders below](/static/img/scale-xtract/webhooks/webhook-tab.webp)

3. Enter the **Callback URL** of your endpoint and choose the **HTTP Method** (POST, PUT or PATCH).
4. Optionally click **Add Header** to add headers, for example a secret token your endpoint checks.
5. Optionally write a **Body (Custom JSON)** using placeholders (**Quick Insert**), and a **Result Mapping (TypeScript)** to reshape the result.
6. Click **Save Webhook**. The toast "Webhook configuration saved." appears.

Through the API, use `PUT jobs/pipelines/{pipelineId}/webhook` instead. Check deliveries in [Inspect webhook deliveries](./procedure-inspect-delivery.md).

## Related

**Rules**

- [Webhook configuration and delivery rules](./constraint-webhook-rules.md)
