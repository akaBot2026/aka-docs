---
id: google-single-sign-on
title: "Set up single sign-on with Google Workspace"
sidebar_label: "Google single sign-on"
sidebar_position: 9.5
description: "Let the users of your company sign in to Akabot Cloud with their Google Workspace accounts, from domain verification to the first sign-in."
displayed_sidebar: cloudSidebar
---

# Set up single sign-on with Google Workspace

After this setup, the users of your company sign in to Akabot Cloud with their Google Workspace account. They do not need a separate Akabot password.

You work in three places:

| Step | What you do | Where |
| --- | --- | --- |
| 1 | Verify your email domain | Akabot Cloud and your DNS provider |
| 2 | Copy the Redirect URI | Akabot Cloud |
| 3 | Configure Google Auth Platform | Google Cloud console |
| 4 | Create the OAuth client | Google Cloud console |
| 5 | Enter the Google details and turn on sign-in | Akabot Cloud |
| 6 | Invite a test user and test the sign-in | Akabot Cloud |
| 7 | Optional: require single sign-on | Akabot Cloud |

## Before you start

- **Akabot Cloud:** you are a System Administrator.
- **DNS:** you can add a TXT record to the domain of your company, for example **company.com**. Any DNS provider works.
- **Google Cloud:** you can create a project, or use an existing one, in the Google Cloud **organization** of your company. Do not use a personal Gmail account.
- **Test account:** you have a Google Workspace account in that domain.

Personal Google accounts (gmail.com and googlemail.com) cannot use single sign-on.

:::important
A company Google account is not enough to open your company in Akabot Cloud. **Invite each person first.** You can invite one person, a few people, or many people at one time. See [Invite users by email](./invite-users-by-email.md) and [Invite users with links](./invite-users-with-links.md). The person must click **Join company** in the invitation email (or open the join link, if you invited with a link), and can then sign in with Google. A person in the same domain who is not invited cannot open your company. People who are already in your company do not need a new invitation.
:::

## Step 1: Verify your email domain

Single sign-on lets in only accounts whose email is in a verified domain. A TXT record in your DNS proves that your company owns the domain.

### Add the domain

1. In **Administration**, click **Security**, then click the **Single sign-on** tab ①.
2. Click **Add domain** ⑤.

   ![Single sign-on tab with the provider list and the Add domain button](/static/img/cloud/user-guide/2-9-sso.webp)

3. In **Domain** ①, type the part of the email address after @, for example **company.com**.
4. Click **Add** ②.

   ![Add domain dialog with the Domain field and the Add button](/static/img/cloud/user-guide/2-9-add-domain.webp)

5. Copy the **Name (host)** ① and the **Value** ② of the TXT record. Keep this dialog open, or click **Verify later** and come back.

   ![Verify domain dialog with the name and the value of the TXT record and the Verify button](/static/img/cloud/user-guide/2-9-google-sso-dns-record.png)

### Add the TXT record to your DNS

At your DNS provider, create this record:

| Field | Value |
| --- | --- |
| Type | `TXT` |
| Name or host | `_akabot-verification.company.com` |
| Value | `akabot-verification=<your code>` |
| TTL | Keep the default |

- Some providers add the domain to the name themselves. In that case, enter only `_akabot-verification`.
- Copy the whole value, including `akabot-verification=`.
- Add a new record. Do not change existing records, such as SPF or DKIM.
- If a record with the name `_akabot-verification` already exists, add the new one next to it. One name can have several TXT records.

### Check the record and verify

1. Check that the record is visible.

   On Windows:

   ```powershell
   nslookup -type=TXT _akabot-verification.company.com
   ```

   On macOS or Linux:

   ```bash
   dig +short TXT _akabot-verification.company.com
   ```

2. When the result shows your value, go back to the dialog and click **Verify** ③. If you closed the dialog, click **⋯** in the row of the domain, then click **Verify**.
3. Check that the domain shows the status **Verified** ①.

   ![Verified domains list with a verified domain](/static/img/cloud/user-guide/2-9-google-sso-domain-verified.png)

DNS changes can take time. If the verification fails, wait a few minutes and try again.

:::note
Repeat this step for each email domain of your company. A subdomain, such as **jp.company.com**, is a separate domain.
:::

## Step 2: Copy the Redirect URI

1. On the **Single sign-on** tab, in the row **Google**, click **⋯**, then click **Set up**.
2. Copy the **Redirect URI** ①.

   ![Sign in with Google dialog with the Redirect URI at the top](/static/img/cloud/user-guide/2-9-sso-google.webp)

3. Keep this browser tab open. Open Google Cloud console in another tab.

The address looks like this:

```text
https://<akabot-address>/identity/realms/<realm>/broker/<company-id>-google/endpoint
```

Always copy the address from the dialog. Each company has its own Redirect URI.

## Step 3: Configure Google Auth Platform

1. Open [Google Cloud console](https://console.cloud.google.com/) with your company account.
2. Select or create a project, for example **akabot-sso**. Check that the project is in the organization of your company.
3. Open **Google Auth Platform**. If the project is not configured yet, click **Get started** and enter these values:

   | Field | Value |
   | --- | --- |
   | **App name** | For example, **Akabot Cloud** |
   | **User support email** | The support email of your company |
   | **Audience** | **Internal** |
   | **Contact information** | The email of an administrator who reads messages from Google |

4. Complete the remaining steps to create the configuration.
5. Click **Audience** ① and check that **User type** is **Internal** ②.

   ![Audience page of Google Auth Platform with the user type Internal](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

With **Internal**, only accounts in your Google organization can sign in. If you cannot select **Internal**, the project is not in an organization. Create the project again in the organization of your company.

Akabot Cloud asks Google only for the basic scopes `openid`, `profile` and `email`.

## Step 4: Create the OAuth client

1. In **Google Auth Platform**, click **Clients** ①, then click **Create client** ②.

   ![Clients page of Google Auth Platform with the Create client button](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. In **Application type** ①, select **Web application**.
3. In **Name** ②, type a name, for example **Akabot SSO**.
4. Leave **Authorized JavaScript origins** empty.
5. Under **Authorized redirect URIs**, click **Add URI** and paste the Redirect URI from Step 2 ③.
6. Click **Create** ④.

   ![Create OAuth client ID page with the application type, the name and the redirect URI](/static/img/cloud/user-guide/2-9-google-sso-create-client.png)

7. Copy the **Client ID** ① and the **Client secret** ②. Then click **OK** ③.

   ![OAuth client created dialog with the client ID and the client secret hidden](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google shows the full client secret only once. Store it in the password manager of your company before you click **OK**. Do not send it by email or chat.
:::

Google can take from 5 minutes to a few hours to apply a new redirect URI.

### If your company restricts access to Google accounts

Do this only if Google shows a message that an administrator blocked the app. A Google Workspace administrator can allow it:

1. Open [Google Admin console](https://admin.google.com/).
2. Go to **Security → Access and data control → API controls**.
3. Click **Manage App Access**, find the app by its client ID, and allow it.

## Step 5: Enter the Google details and turn on sign-in

1. Go back to the **Sign in with Google** dialog in Akabot Cloud.
2. In **Client ID** ② and **Client secret** ③, paste the values from Step 4.
3. In **Google Workspace domains** ④, select one or more verified domains.
4. Optional: in **Default groups** ⑤, select groups. They do not apply to people that you invite (see [How new users get their first access](#how-new-users-get-their-first-access)).
5. Keep **Show the button on the sign-in page** ⑥ selected.
6. Click **Save** ⑦.

   ![Sign in with Google dialog: redirect URI, client ID, client secret, domains, default groups and Save](/static/img/cloud/user-guide/2-9-sso-google.webp)

7. Check that the row **Google** shows the status **Active** ①.

   ![Provider list with Google active](/static/img/cloud/user-guide/2-9-google-sso-active.png)

### How new users get their first access

Single sign-on confirms who a person is. It does not add the person to your company. A new user gets access in this order:

1. You invite the person and select the roles and groups in the invitation. See [Invite a user](./users.md#invite-a-user).
2. The person clicks **Join company** in the invitation email.
3. The person signs in with Google and gets the roles and groups of the invitation.

**Default groups** and **First sign-in default group** do not change the access of an invited person. You can leave them empty.

:::note
Invite people after Google shows the status **Active**. The invitation then asks them to sign in with Google, and they do not create a password.
:::

## Step 6: Test the sign-in

Stay signed in as an administrator and test in a private browser window. If something is wrong, you can still change the settings.

1. Invite your test account, as described in [Invite a user](./users.md#invite-a-user). If the account is already a user of your company, skip steps 1 and 2.
2. Open the invitation email of the test account in a private window and click **Join company**.
3. In the private window, open the Akabot Cloud address of your company.
4. Click **Sign in with Google** ①.

   ![Akabot Cloud sign-in page with the Sign in with Google button](/static/img/cloud/user-guide/2-9-google-sso-sign-in-page.png)

5. On the Google page, sign in with your test account.

   ![Google sign-in page that opens from Akabot Cloud](/static/img/cloud/user-guide/2-9-google-sso-google-page.png)

6. In the administrator window, go to **Administration → Accounts & groups → Users** and open the test user. Check the name, the email, the sign-in source, the roles and the groups.

Also test these cases:

| Who signs in | Expected result |
| --- | --- |
| A company account that you did not invite | The person cannot open your company. |
| A person who is already a user of your company with the same email | The person signs in as that user and keeps the same roles and groups. |
| A personal gmail.com account | The sign-in is refused. |
| One invited account from each domain, if you selected several | Each account can sign in. |

## Step 7: Require single sign-on (optional)

By default, users can sign in with a password or with Google. Do this step only after the test in Step 6 succeeds.

1. In **Security**, click the **Sign-in security** tab.
2. Under **Sign-in options for company accounts**, select **Single sign-on only** ②.
3. Click **Save** ③ and confirm.

   ![Sign-in options for company accounts with Single sign-on only and the Save button](/static/img/cloud/user-guide/2-9-signin-options.webp)

After this change:

- Users with an email in a single sign-on domain cannot sign in with a password or reset it. This also applies when they open another company on Akabot Cloud.
- Members of the **System Administrators** group can still use their password. Keep at least one System Administrator with a working password, in case Google sign-in is not available.
- Users with an email in another domain, such as guests and partners, see no change.
- Passwords are blocked, not deleted. To allow them again, select **All available methods**.

## Manage single sign-on

### What changes for your users

- **Name and email:** Akabot Cloud updates them from Google at each sign-in. Users cannot change them in Akabot Cloud.
- **Multi-factor authentication:** Akabot Cloud does not ask for a second factor after a Google sign-in. Turn on 2-Step Verification in Google Workspace.
- **New people:** invite each person, also when the person has a company Google account. The person clicks **Join company** in the email and signs in with Google, without a password.
- **People who leave:** suspend the Google account and also deactivate the user in Akabot Cloud. A person who still has an Akabot password can sign in with it, unless you require single sign-on.

### Change the client secret

1. In **Google Auth Platform → Clients**, open the client and click **Add Secret**.
2. In Akabot Cloud, in the row **Google**, click **⋯**, then click **Edit**. Paste the new secret and click **Save**. If you leave the field empty, the old secret stays.
3. Test the sign-in in a private window.
4. In Google, click **Disable** for the old secret. Test again, then delete the old secret. You cannot undo the deletion.

:::note
Google deletes OAuth clients that are not used for six months. Google sends an email 30 days before, so keep the **Contact information** in Google Auth Platform up to date. You can restore a deleted client within 30 days.
:::

### Turn off or remove Google sign-in

Users who were created by single sign-on may not have an Akabot password. Before you turn off Google sign-in, ask them to create one with **Forgot Password?**. If you selected **Single sign-on only**, change it to **All available methods** first.

In the row **Google**, click **⋯** and select one option:

| Option | What it does |
| --- | --- |
| **Deactivate** | Hides the button and stops Google sign-in. The settings stay. |
| **Delete** | Removes the settings. The users stay in Akabot Cloud, but they cannot sign in with Google. |

To delete a verified domain, first turn off Google sign-in or remove the domain from the Google settings.

## Troubleshooting

### Domain and settings

| Problem | Common cause | What to do |
| --- | --- | --- |
| The TXT record is not found. | The DNS change is not visible yet, the value is wrong, or the name contains the domain twice, such as `_akabot-verification.company.com.company.com`. | Check the record with the command in [Step 1](#check-the-record-and-verify), correct it, and try again. |
| The domain is already used by another organization. | Another company on Akabot Cloud has this domain. | If your company has a second Akabot Cloud company, delete the domain there. Otherwise, contact Akabot support. |
| The domain is verified by Akabot support, but you cannot use it for single sign-on. | A domain that support verifies works only for copied links. | Add the TXT record and click **Verify**. |
| There is no domain to select in **Google Workspace domains**. | No domain is verified with a DNS record. | Complete [Step 1](#step-1-verify-your-email-domain). |
| You cannot select **Single sign-on only**. | Google sign-in is not active, or it has no verified domain. | Complete [Step 5](#step-5-enter-the-google-details-and-turn-on-sign-in). |

### Sign-in

| Problem | Common cause | What to do |
| --- | --- | --- |
| Google shows `redirect_uri_mismatch`. | The redirect URI in Google is not exactly the same as in Akabot Cloud. | Copy the Redirect URI again. If you just changed it, wait until Google applies the change. |
| Google shows `org_internal`. | The account is not in the Google organization of the project. | Use a company account. Check that the project is in the correct organization. |
| Google shows `invalid_client`, or the sign-in fails after you select an account. | The client ID or the secret is wrong, or the secret or the client was disabled or deleted. | Check the client in Google. Enter the secret again in Akabot Cloud. |
| Google says that an administrator blocked the app. | Your company restricts access to Google accounts. | See [If your company restricts access to Google accounts](#if-your-company-restricts-access-to-google-accounts). |
| Akabot Cloud says that your company does not allow this account. | The email is not in a selected, verified domain. | Use a company email, or verify and select the domain. |
| The **Sign in with Google** button does not show. | Google sign-in is off, the address is not the address of your company, or the email that you typed is not in a domain of your company. | Check the status of the row **Google**, the address and the email. |
| Google accepts the account, but the person cannot open your company. | The person is not invited, or did not click **Join company** in the invitation email. | Invite the person, or send the invitation again. Ask the person to click **Join company**, then sign in with Google. |
| The user signs in but cannot see the expected services. | The roles and groups of the user do not give enough access. | Give the user the correct role or group. |

When you contact Akabot support, send the time of the error, the email of the user, a screenshot of the message and the client ID. Never send the client secret.

## Google documentation

- [Get started with Google Auth Platform](https://support.google.com/cloud/answer/15544987)
- [Manage the app audience](https://support.google.com/cloud/answer/15549945)
- [Manage OAuth clients](https://support.google.com/cloud/answer/15549257)
- [Control which apps access Google Workspace data](https://support.google.com/a/answer/7281227)

## Related topics

- [Security](./security.md)
- [Users](./users.md)
- [Groups](./groups.md)
