---
title: "Email"
description: "Administrators connect one or more invoice mailboxes so the system reads invoice attachments from incoming email automatically."
id: connect-mailbox
sidebar_label: Email
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Email

Administrators connect one or more invoice mailboxes so the system reads invoice attachments from incoming email automatically. Each mailbox is read over IMAP; you sign in to it with your Google or Microsoft account.

**When to use:**

- A supplier sends electronic invoices to a shared company email address.
- The administrator wants emailed invoices to appear automatically in Invoice Management, without anyone uploading them.
- The administrator wants invoices from one mailbox to go straight to a specific unit.

**Required permission:** admin

**On this page:**

- [The Email source](#the-email-source)
- [Add a mailbox](#add-a-mailbox)
- [Choose a sign-in method](#choose-a-sign-in-method)
- [Sign in with Google](#sign-in-with-google)
- [Sign in with Microsoft](#sign-in-with-microsoft)
- [Other sign-in methods](#other-sign-in-methods)

## The Email source

**Email** is one of the sources on **Administration** → **Invoice configuration** → **Incoming invoices**. Its card reads "Reads invoices attached to messages in invoice mailboxes over IMAP." and shows how many mailboxes are connected and when they last synced, for example "1 mailbox · Last synced 15/12/2026 13:11".

- Turn on the toggle on the right of the card to receive invoices from email. Invoices from enabled sources go to **Invoice Management**.
- Click the arrow on the left of the card to expand it. The expanded card lists the connected mailboxes and the source settings: **Sync frequency**, **Accepted formats** (XML, PDF, Image), **Maximum file size** and **Check on the e-invoice portal**. See [Source settings](configure.md).

Only messages received after a mailbox's first scan are read; older messages already in the mailbox are not imported.

Gmail and Outlook mailboxes can also be connected through AkaConnect instead of signing in here: see [AkaConnect](connect-akaconnect.md).

## Add a mailbox

Open the Email card, click **Add mailbox**, choose the receiving unit, enter the email address, pick a sign-in method, fill in its fields, test the connection and click **Add**.

### Steps

1. Open **Administration** → **Invoice configuration** → **Incoming invoices** (administrators only, on desktop).
2. On the **Email** card, turn on the toggle if it is off, then expand the card.
3. Click **Add mailbox**. The **Add invoice mailbox** dialog opens. It reminds you that passwords and secret keys are encrypted and are not shown again after saving.
4. In **Receiving unit**, choose where invoices from this mailbox go:
   - Leave it empty (**All units**): invoices go to **Unallocated**, where a department lead, operator or admin assigns each one to a unit; see [Invoice allocation](../invoices/allocate-unit.md).
   - Select one unit: invoices from this mailbox are assigned to that unit automatically.
5. Enter the **Email address** of the mailbox (required).
6. Under **Sign-in method**, choose **Google** or **Microsoft**. A **Setup steps** box appears under the list, and the right side of the dialog shows the fields for that method: see [Sign in with Google](#sign-in-with-google) or [Sign in with Microsoft](#sign-in-with-microsoft). Until you choose, the right side reads "Choose a sign-in method on the left to continue…".
7. Fill in every field marked with **\***, then sign in with the provider. The dialog notes "Fill in all fields marked * to test the connection and save."
8. Click **Test connection** at the bottom left and wait for the result.
9. Click **Add** (or **Cancel** to close without saving). The mailbox appears on the Email card with its status; use the pencil icon to edit it and the trash icon to remove it.
10. The system scans the mailbox at the source's **Sync frequency**. The first scan only records the mailbox's current position. After that, each attachment in an accepted format becomes an invoice with source **Email** in **Invoice Management**, goes to the receiving unit chosen in step 4, and passes through the same checks as uploaded invoices. To scan right away, an administrator or operator can click **Sync now** on the Email source in **Invoice Management**.

## Choose a sign-in method

| Sign-in method | Use it for | IMAP server |
| --- | --- | --- |
| **Google** | Gmail and Google Workspace mailboxes | imap.gmail.com, port 993 (set automatically) |
| **Microsoft** | Microsoft 365 and Outlook mailboxes | outlook.office365.com, port 993 (pre-filled, can be changed) |

Both methods use OAuth: you create an app with the provider, copy its details into the dialog, then sign in with the mailbox's own account so the system can read it. You never enter the mailbox password.

## Sign in with Google

### Setup steps

These are the steps shown in the dialog's **Setup steps** box:

1. In Google Cloud Console, create an OAuth client of type **Web application** (enable the Gmail API if asked).
2. Add the **Redirect URL** shown in the dialog to the client's authorized redirect URIs.
3. Copy the client ID and client secret into the form.
4. Click **Sign in with Google** and allow access to the mailbox (scope https://mail.google.com/, together with openid and email to read the account address).
5. The IMAP server is imap.gmail.com, port 993.

### Fields

- **Client ID** (required), for example 123456789012-abc123.apps.googleusercontent.com.
- **Client secret**.
- **Import Google client JSON**: fills in the client ID and secret from the JSON file you downloaded from Google Cloud Console.
- **Redirect URL**: read-only, with a copy button. Add exactly this URL to the list of allowed redirect URIs of the OAuth client.
- **Sign in with Google**: available once the required fields are filled in. Sign in with the account that matches **Email address** and grant access in the pop-up window. **Test connection** and **Add** stay unavailable until you have signed in.

## Sign in with Microsoft

### Setup steps

These are the steps shown in the dialog's **Setup steps** box:

1. Register a web app in Microsoft Entra for your account type and create a client secret.
2. Add the delegated permissions **IMAP.AccessAsUser.All**, **openid**, **profile**, **email** and **offline_access**.
3. Add the web **Redirect URL** shown in the dialog. You can import the app's manifest, then enter the secret separately.
4. Click **Sign in with Microsoft** with the mailbox address and grant access.
5. Test the connection, then save. Renew the client secret before it expires.

### Fields

- **IMAP server** (required, pre-filled with outlook.office365.com) and **Port** (required, 993).
- **Microsoft account type**, for example **Work or school**.
- **Directory (tenant) ID** (required).
- **Client ID** (required).
- **Client secret** (required).
- **Import Microsoft app JSON or Entra manifest**: fills in the app details from a JSON file; enter the secret separately.
- **Redirect URL**: read-only, with a copy button. Add exactly this URL to the list of allowed redirect URIs of the app.
- **Sign in with Microsoft**: available once the required fields are filled in. Sign in with the mailbox address and grant access.

## Other sign-in methods

Earlier versions of the dialog also offered **App password** and **OAuth - Other identity provider**. The current dialog shows only **Google** and **Microsoft**; if your **Sign-in method** list still includes the other options, they work as follows.

- **App password**: enter the **IMAP server** (for example imap.congty.vn), check the **Port** (993), enter the **Username** if it differs from the email address, and enter the mailbox's **App password**. When editing, leave the password blank to keep the saved one; this works only if the server has not changed ("Enter password: the saved password cannot be kept when changing the server.").
- **OAuth - Other identity provider**: create a client that uses the client-credentials flow and can read mailboxes over IMAP, then enter the **Token URL** (must start with https://), **Client ID**, **Client secret**, optional **Scope**, and the **IMAP server** and **Port**.

## Troubleshooting

- "Authentication error": wrong client ID, client secret or password. "Unable to connect": wrong IMAP server or port. "This IMAP server is not allowed.": the server is blocked by the system (for example, an internal address); use another server.
- "This mailbox has already been added.": the address is already in the list.
- "Password encryption key is not configured. Contact your system administrator.": the system operations team must configure this; an organization administrator cannot fix it.
- "Your browser blocked the sign-in window.": click **Open sign-in page** or allow pop-ups for the site.
- "The Google sign-in session was for a different email address.": sign in again with the account that matches **Email address**.
- "Google did not return a long-lived token…": remove the app's access in your Google account, then sign in again.
- "Google rejected the Client ID or Client secret.": check the client details in Google Cloud Console.
- "This Token URL is not allowed.": use a different HTTPS Token URL (Other identity provider only).
- When editing a mailbox: leave **Client secret** blank to keep the saved secret, unless you change the client ID, the Token URL or the server. If you change the email address or the client ID, sign in with Google or Microsoft again.

## Notes

- **[Source scope](overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

## Related

- [Source settings](configure.md) — Turn sources on or off and set formats, file size, sync frequency and e-invoice portal checks.
- [AkaConnect](connect-akaconnect.md) — Connect Gmail or Outlook mailboxes through AkaConnect instead.
