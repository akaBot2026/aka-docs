---
title: "Webhook endpoint rules"
description: "Webhook paths must be unique; a disabled endpoint or a disallowed origin rejects requests."
id: webhook
sidebar_label: "Webhook endpoint rules"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Webhook endpoint rules

Webhook paths must be unique; a disabled endpoint or a disallowed origin rejects requests.

**Requirement level:** Required

- **Name** is required and under 255 characters; **Description** is under 500 characters.
- The webhook path is required and must be unique ("Webhook with path … already exists").
- **HTTP Method** is required (POST or PUT). **Response Code** is between 100 and 599.
- A disabled endpoint rejects requests ("Webhook is disabled").
- Requests from an origin outside **Allowed Origins** are rejected.

## Used in these guides

- [Create a webhook endpoint](../../guides/integration/create-webhook.md) — Create a webhook URL so external systems can send events to the platform, with authentication and response settings.
