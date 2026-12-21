---
title: "Create a webhook endpoint"
description: "Create a webhook URL so external systems can send events to the platform, with authentication and response settings."
id: create-webhook
sidebar_label: "Create a webhook endpoint"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a webhook endpoint

Create a webhook URL so external systems can send events to the platform, with authentication and response settings.

**Required permissions:** IT Operator

## Before you start

- **[Webhook endpoint rules](../../reference/integration/webhook.md)**\
  Webhook paths must be unique; a disabled endpoint or a disallowed origin rejects requests.

## Steps

1. In Control Room, open **Webhook Endpoints** and click **Create**.

   ![Webhook Endpoints page: table of Name, Webhook URL, Method, Status, Description; Refresh and Create buttons](/static/img/ai-agent-platform/control-room/webhooks.webp)
2. Under **Webhook URL**, click **Generate** to create the path, then **Copy Webhook URL**.
3. Enter the **Name** and **Description**.
4. Under **HTTP Configuration**, choose the **HTTP Method** (POST or PUT), **Credentials** (or **No Authentication**), **Response Code**, **Response Data** and **Allowed Origins**.
5. Optional: fill in **Webhook Verification** if the sending system needs to verify the endpoint.
6. Save. Paste the webhook URL into the external system.
7. To test, choose **Test** on the webhook's row and watch the **Webhook Event Stream**; see the history under **View histories**.

   ![Request Histories page of a webhook: table of Data and Created Date for the received requests](/static/img/ai-agent-platform/control-room/webhook-history.webp)

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

