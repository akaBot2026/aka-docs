---
id: company-notifications
title: "Notifications for the company"
sidebar_label: "Notifications for the company"
sidebar_position: 12
description: "Send announcements to all users of your company and set company-wide notification policies."
displayed_sidebar: cloudSidebar
---

# Notifications for the company

On the **Notifications** page, you send time-bound announcements to all users in your company and set which notification channels are default or mandatory.

## Send an announcement

Announcements are time-bound notices, for example scheduled maintenance, for all users in your company.

1. In **Administration**, click **Notifications**. The **Announcements** tab ① opens. It lists the announcements. Each one shows its severity, status and active window ④.
2. Click **New announcement** ③.

   ![Announcements tab with the Policies tab, the New announcement button and an announcement in the list](/static/img/cloud/user-guide/2-12-announcements.webp)

3. In the **New announcement** form, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Title** ① (required) | The title of the announcement, for example **Scheduled maintenance on Saturday**. |
   | **Severity** ② | The level of the announcement. Select a value from the list, for example **INFO**. |
   | **Message** ③ (required) | The text of the announcement, for example **Akabot Cloud will be unavailable from 22:00 to 23:00.** |
   | **Start time** and **End time** ④ (**End time** is required) | The period when the announcement is active. Times use the local time zone shown at the top of the form. |
   | **Relative link** ⑤ | Optional. A link inside Akabot Cloud. |

4. Click **Publish announcement** ⑥.

   ![New announcement form with title, severity, message, start and end time, relative link and Publish announcement](/static/img/cloud/user-guide/2-12-new-announcement.webp)

## Set notification policies

Policies set the company-wide defaults and the mandatory notification channels.

1. In **Notifications**, click the **Policies** tab ①.
2. Read the rule ②. **Default** applies to new users, and users can opt out. **Mandatory** enforces delivery, and users cannot turn it off.
3. For each event type, set **Default** and **Mandatory** for **In-app** and **Email** ③, ⑤. Use the switches in the row of the event.
4. Click **Save** ⑥.

   ![Policies tab with the rule, the In-app and Email columns, System required events and Save](/static/img/cloud/user-guide/2-12-policies.webp)

:::note
Events marked **System required** ④ cannot be changed.
:::

## Related topics

- [Notifications](../getting-started/notifications.md)
- [Email (SMTP)](./email-smtp.md)
