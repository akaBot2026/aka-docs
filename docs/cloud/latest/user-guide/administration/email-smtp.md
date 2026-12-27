---
id: email-smtp
title: "Email (SMTP)"
sidebar_label: "Email (SMTP)"
sidebar_position: 11
description: "Set up the SMTP mail server that Akabot Cloud uses to send invitations and notifications."
displayed_sidebar: cloudSidebar
---

# Email (SMTP)

Akabot Cloud sends invitations and notifications through your mail server. Set up the SMTP server and the sender here so that users receive these emails.

:::note
If your company uses Google Workspace, you can send these emails from a Gmail mailbox of your company, without its password. See [Send emails with Google Workspace](./google-email-sender.md).
:::

## Set up the mail server

1. In **Administration**, click **Email**.
2. Read the warning ①, if it shows. For example, when the SMTP hostname is **localhost**, the warning asks you to configure a reachable SMTP server before the system sends invitation or notification emails.
3. In **SMTP server** ②, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Hostname** (required) | The host name of your SMTP server. |
   | **Port** (required) | The port of your SMTP server. |
   | **Encryption** (required) | Select the encryption of the connection from the list. |

4. If the mail server needs a user name, select **The server requires authentication** ③.
5. Enter the **Username** and **Password** ④ (both required).
6. In **Sender details** ⑤, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Address** (required) | The email address that the emails come from. |
   | **Name** (required) | The sender name that users see. |

7. Click **Test mail settings** ⑥.
8. Click **Save** ⑦.

   ![Email page with the SMTP server, authentication, sender details, Test mail settings and Save](/static/img/cloud/user-guide/2-11-email-smtp.webp)

## Related topics

- [Send emails with Google Workspace](./google-email-sender.md)
- [Users](./users.md)
