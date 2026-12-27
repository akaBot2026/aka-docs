---
id: google-email-sender
title: "Send emails with Google Workspace"
sidebar_label: "Email with Google"
sidebar_position: 11.5
description: "Let Akabot Cloud send invitations and notifications from a Gmail mailbox of your company, from the Google Cloud setup to the first test email."
displayed_sidebar: cloudSidebar
---

# Send emails with Google Workspace

After this setup, Akabot Cloud sends invitations and notifications from a Gmail mailbox of your company, for example **no-reply@company.com**. You sign in to the mailbox with Google. You do not enter its password in Akabot Cloud.

| Step | What you do | Where |
| --- | --- | --- |
| 1 | Copy the Redirect URI | Akabot Cloud |
| 2 | Turn on the Gmail API | Google Cloud console |
| 3 | Configure Google Auth Platform | Google Cloud console |
| 4 | Create the OAuth client | Google Cloud console |
| 5 | Sign in with the sending mailbox | Akabot Cloud |
| 6 | Send a test email and save | Akabot Cloud |

This page is about **sending email**. To let users sign in to Akabot Cloud with Google, see [Set up single sign-on with Google Workspace](./google-single-sign-on.md).

## Before you start

- **Akabot Cloud:** you are a System Administrator.
- **Google Cloud:** you can create a project, or use an existing one, in the Google Cloud **organization** of your company.
- **Sending mailbox:** you have a Google Workspace account with Gmail and can sign in to it. It must be a user account, not a group. It must be in the same organization as the project.

We recommend a separate mailbox for Akabot Cloud, such as **no-reply@company.com**. The connection then does not depend on the account of one person. A personal gmail.com account cannot be used.

:::note
Akabot Cloud asks Google only for permission to **send** email from this mailbox. It cannot read the emails in it.
:::

## Step 1: Copy the Redirect URI

1. In **Administration**, click **Email**.
2. If the page shows **Mail server**, select **Use your own mail server**.
3. In **Send through**, select **OAuth 2.0** ①.
4. In **Provider** ②, select **Google**.
5. Copy the **Redirect URI** ③.

   ![Email page with OAuth 2.0, the provider Google and the Redirect URI](/static/img/cloud/user-guide/2-11-google-email-redirect-uri.png)

6. Keep this browser tab open. Open Google Cloud console in another tab.

The address looks like this:

```text
https://<akabot-address>/portal/google-mail-callback
```

Always copy the address from the page. It is not the same as the Redirect URI for single sign-on.

## Step 2: Turn on the Gmail API

1. Open [Google Cloud console](https://console.cloud.google.com/) with your company account.
2. Select or create a project. Check that the project is in the organization of your company. You can use the same project as for single sign-on.
3. In the menu, go to **APIs & Services → Library**.
4. Search for **Gmail API** and open it.
5. Click **Enable**. When the API is on, the page shows **API Enabled** ①.

   ![Gmail API page in Google Cloud console with the status API Enabled](/static/img/cloud/user-guide/2-11-google-email-gmail-api.png)

## Step 3: Configure Google Auth Platform

If you already configured this project for single sign-on, only check point 3.

1. Open **Google Auth Platform**. If the project is not configured yet, click **Get started** and enter these values:

   | Field | Value |
   | --- | --- |
   | **App name** | For example, **Akabot Cloud** |
   | **User support email** | The support email of your company |
   | **Audience** | **Internal** |
   | **Contact information** | The email of an administrator who reads messages from Google |

2. Complete the remaining steps to create the configuration.
3. Click **Audience** ① and check that **User type** is **Internal** ②.

   ![Audience page of Google Auth Platform with the user type Internal](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

:::note
**Internal** limits who can sign in to the app, not who can receive email. Akabot Cloud can still send to addresses outside your company.
:::

If you cannot select **Internal**, the project is not in an organization. Create the project again in the organization of your company.

## Step 4: Create the OAuth client

1. In **Google Auth Platform**, click **Clients** ①, then click **Create client** ②.

   ![Clients page of Google Auth Platform with the Create client button](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. In **Application type** ①, select **Web application**.
3. In **Name** ②, type a name, for example **Akabot Email**.
4. Leave **Authorized JavaScript origins** empty.
5. Under **Authorized redirect URIs**, click **Add URI** and paste the Redirect URI from Step 1 ③.
6. Click **Create** ④.

   ![Create OAuth client ID page with the application type, the name and the redirect URI](/static/img/cloud/user-guide/2-11-google-email-create-client.png)

7. Copy the **Client ID** ① and the **Client secret** ②. Then click **OK** ③.

   ![OAuth client created dialog with the client ID and the client secret hidden](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google shows the full client secret only once. Store it in the password manager of your company before you click **OK**. Do not send it by email or chat.
:::

Google can take from 5 minutes to a few hours to apply a new redirect URI.

## Step 5: Sign in with the sending mailbox

1. Go back to the **Email** page in Akabot Cloud.
2. In **Client ID** ① and **Client secret** ②, paste the values from Step 4.
3. Click **Sign in with Google** ③. Google opens in a separate window.

   ![Client ID, Client secret and the Sign in with Google button](/static/img/cloud/user-guide/2-11-google-email-sign-in.png)

4. Select or sign in to the **sending mailbox**, not your own account. If Google shows **You're signing back in**, click **Continue**.
5. Check that the sending mailbox ① is correct and that the only permission is **Send email on your behalf** ②. If the permission has a checkbox, select it.
6. Click **Allow** ③.

   ![Google page that asks for permission to send email on behalf of the sending mailbox](/static/img/cloud/user-guide/2-11-google-email-consent.png)

7. The window closes. Check that the **Email** page shows **Signed in as** and the address of the sending mailbox.

Do not reload the **Email** page before you save. Otherwise, you must enter the values and sign in again.

### If your company restricts access to Google accounts

Do this only if Google shows a message that an administrator blocked the app. A Google Workspace administrator can allow it:

1. Open [Google Admin console](https://admin.google.com/).
2. Go to **Security → Access and data control → API controls**.
3. Click **Manage App Access**, find the app by its client ID, and allow it.

## Step 6: Send a test email and save

1. Check that the correct mailbox is signed in ①.
2. In **Sender name** ②, type the name that people see, for example **Akabot Cloud**.
3. In **Sender address** ③, keep the address of the mailbox. Akabot Cloud fills it in after the sign-in.
4. In **Send a test to** ④, type an address **outside your company**.
5. Click **Send test email** ⑤. The test uses the settings on the page, even before you save.
6. Open the mailbox of the recipient and check the inbox and the spam folder.
7. Click **Save** ⑥.

   ![Email page after the sign-in, with the sender, the test email and the Save button](/static/img/cloud/user-guide/2-11-google-email-sender-test.png)

8. Check that the page shows **Email is on.** ①

   ![Email page with the status Email is on](/static/img/cloud/user-guide/2-11-google-email-on.png)

:::important
Akabot Cloud does not use the new settings until you click **Save**.
:::

The page can still show **No email has been sent with these settings yet.** This is normal: the test email does not count.

## Help your emails reach the inbox

Set up these three records for the domain of the sending mailbox. If your company already sends email with Google Workspace, they may already be in place.

| Record | Where to set it up | Google guide |
| --- | --- | --- |
| **SPF** | DNS | [Set up SPF](https://knowledge.workspace.google.com/admin/security/set-up-spf) |
| **DKIM** | Google Admin console: **Apps → Google Workspace → Gmail → Authenticate email**, and DNS | [Set up DKIM](https://knowledge.workspace.google.com/admin/security/set-up-dkim) |
| **DMARC** | DNS, after SPF or DKIM | [Set up DMARC](https://knowledge.workspace.google.com/admin/security/set-up-dmarc) |

## Know the limits

- **Emails per day:** Google limits how much one mailbox can send in 24 hours: 2,000 messages for a paid Google Workspace account and 500 for a trial account. There are also limits on recipients, and Google can change them. See [Gmail sending limits](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace).
- **Not for bulk email:** use this setup for invitations and notifications.
- **Rules of your company:** if your Google Workspace administrator restricts which addresses users can write to, the same rule applies to emails from Akabot Cloud.

## Manage the connection

### When you must sign in again

The sign-in stays valid until one of these happens:

- The password of the mailbox changes.
- Someone removes the access of the app in the Google account.
- The connection is not used for six months.

The **Email** page then shows **Emails are not being delivered.** To fix it, click **Sign in again**, sign in with the same mailbox, and click **Save**.

### Use another mailbox

Click **Change account**, sign in with the new mailbox, check the sender address, and click **Save**.

### Change the client secret

1. In **Google Auth Platform → Clients**, open the client and click **Add Secret**.
2. On the **Email** page, click **Edit app settings** and paste the new secret in **Client secret**.
3. Click **Change account** and sign in with the **same** mailbox. The new secret is used only after this sign-in.
4. Send a test email, then click **Save**.
5. In Google, click **Disable** for the old secret. Send another test email, then delete the old secret. You cannot undo the deletion.

## Troubleshooting

### Sign in with Google

| Problem | Common cause | What to do |
| --- | --- | --- |
| Google shows `redirect_uri_mismatch`. | The redirect URI in Google is not exactly the same as in Akabot Cloud, or Google has not applied it yet. | Copy the Redirect URI again. If you just added it, wait and try again. |
| Google shows `org_internal`. | The mailbox is not in the Google organization of the project. | Use a mailbox of your company. Check that the project is in the correct organization. |
| Google says that an administrator blocked the app. | Your company restricts access to Google accounts. | See [If your company restricts access to Google accounts](#if-your-company-restricts-access-to-google-accounts). |
| The browser blocked the Google window. | Pop-ups are blocked. | Allow pop-ups for this page and try again. |
| Google did not accept the client ID or client secret. | A value is wrong, or the secret or the client was disabled or deleted. | Check the client in Google and paste both values again. |
| Sending email was not allowed. | The permission to send email was not selected. | Sign in again and allow it. |
| The sign-in took too long. | The Google window was open for too long. | Click **Sign in with Google** again. |

### Send email

| Message | What to do |
| --- | --- |
| **Google does not let this account send email** | Check that the Gmail API is on in the project and that the account has Gmail. Then sign in again. |
| **This Google account has no Gmail** | In Google Admin console, check that the account has a license with Gmail and that Gmail is turned on for it. Or sign in with another mailbox. |
| **The sign-in with Google is no longer valid** | Sign in again with the same mailbox and click **Save**. |
| **Google did not accept the OAuth client** | Check the client ID and the client secret, and that the client still exists in Google Cloud. |

If the test is sent but does not arrive:

1. Check the spam folder and the address.
2. Check [SPF, DKIM and DMARC](#help-your-emails-reach-the-inbox).
3. Ask your Google Workspace administrator about a **Restrict delivery** rule: **Apps → Google Workspace → Gmail → Compliance**.

When you contact Akabot support, send the time of the error, the sending mailbox, a screenshot of the message and the client ID. Never send the client secret.

## Google documentation

- [Enable Google Workspace APIs](https://developers.google.com/workspace/guides/enable-apis)
- [Manage the app audience](https://support.google.com/cloud/answer/15549945)
- [Manage OAuth clients](https://support.google.com/cloud/answer/15549257)
- [Restrict email to authorized addresses or domains](https://knowledge.workspace.google.com/admin/gmail/advanced/restrict-email-messages-to-authorized-addresses-or-domains-only)

## Related topics

- [Email (SMTP)](./email-smtp.md)
- [Set up single sign-on with Google Workspace](./google-single-sign-on.md)
- [Users](./users.md)
