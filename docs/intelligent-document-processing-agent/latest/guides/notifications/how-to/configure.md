---
title: "Change notification preferences"
description: "Turn notifications, the In-App and Browser channels, and each notification group or event on or off."
id: configure
sidebar_label: "Change notification preferences"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Change notification preferences

## Steps

1. Click the bell in the header, then click the gear labeled **Notification Preferences**.
2. Turn off **Allow Notifications** to stop all notifications on every channel. Keep it on to receive any.

   ![Notification Preferences: (2) Allow Notifications switch, (3) In-App and Browser channel switches, (4) Document Processing group checkbox, (5) its expanded events Processing Completed, Processing Failed and Review Required](/static/img/scale-xtract/notifications/preferences.webp)

3. Under **Channels**, turn **In-App** (bell list and toasts while the app is open) and **Browser** (system alerts while the tab is in the background, on this device only) on or off. Browser needs In-App on; turning it on asks the browser for permission.
4. Under **Notification Types**, check or uncheck a group to turn all its events on or off: **Document Processing**, **Quota**, **AI Pipeline Generation** or **Webhook**. Each group shows how many of its events are on.
5. To choose single events, click the group name to expand it and check or uncheck events, for example **Processing Completed**, **Processing Failed** and **Review Required**. Hover over an event's information icon to see when it is sent. Changes save as you click.

Events per group:

- Document Processing: Processing Completed, Processing Failed, Review Required.
- Quota: Quota Running Low, Quota Exhausted, Quota Expired, Quota Expiring Soon.
- AI Pipeline Generation: AI Configuration Ready, AI Configuration Failed.
- Webhook: Webhook Retries Exhausted.

Turning an event back on does not replay notifications missed while it was off. Turning notifications off hides future items only; existing notifications stay in the list. Email delivery is not available.

## Troubleshooting

- If the channel switches and Notification Types are disabled, turn on **Allow Notifications** first.
- "Blocked by your browser. Allow notifications for this site in your browser settings.": allow notifications for the site in the browser, then turn **Browser** on again.
- "Turn on In-App to receive browser alerts.": turn on **In-App** first.

## Used in these guides

- [Choose which notifications I receive](../configure.md) — Turn notifications on or off by channel (In-App, Browser), by event group, or for single events.
- [Open and read notifications](review.md) — Open the notification list, follow links to affected items, or change read status.
