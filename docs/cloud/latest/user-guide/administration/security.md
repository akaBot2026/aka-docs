---
id: security
title: "Security"
sidebar_label: "Security"
sidebar_position: 9
description: "Set up multi-factor authentication, single sign-on and the IP allowlist for your company."
displayed_sidebar: cloudSidebar
---

# Security

The **Security** page has three tabs: **Sign-in security**, **Single sign-on** and **IP allowlist** ①. Use them to control how the users of your company sign in.

:::important
Settings on this page apply to the whole company. Check each change before you click **Save**.
:::

## Set up multi-factor authentication

Multi-factor authentication (MFA) applies to this company only. Users verify with the methods that you allow. Users who sign in with single sign-on use their company's MFA instead.

1. In **Administration**, click **Security**. The **Sign-in security** tab opens ①.
2. Turn on **Enable multi-factor authentication** ②.
3. In **MFA requirement** ③, select one option:

   | Option | What it does |
   | --- | --- |
   | **Enforce MFA for all users** | Every user in this company must verify with a second factor when signing in. |
   | **Allow users to enable MFA** | Users can turn on MFA in **Manage account**, or an administrator can require it for specific users. |

4. In **Allowed verification methods** ④, select one option:

   | Option | What it does |
   | --- | --- |
   | **Authenticator app or email verification code** | Recommended. Users with an authenticator app can use it or switch to email. Users without a smartphone verify by email. |
   | **Authenticator app only** | Users must set up an authenticator app (TOTP) and save backup codes. |
   | **Email verification code only** | Users receive a 6-digit verification code by email. No authenticator app is required. |

   ![Sign-in security tab: tabs, MFA switch, MFA requirement and allowed verification methods](/static/img/cloud/user-guide/2-9-signin-security.webp)

5. Scroll to **Sign-in options for company accounts**. Company accounts have an email in a verified domain that one of your single sign-on providers covers. Select one option:

   | Option | What it does |
   | --- | --- |
   | **All available methods** ① | People sign in with their password or with single sign-on. |
   | **Single sign-on only** ② | Turn on single sign-on for a verified domain of your company first. |

6. Click **Save** ③.

   ![Sign-in options for company accounts and the Save button](/static/img/cloud/user-guide/2-9-signin-options.webp)

:::note
**Single sign-on only** works only after you turn on single sign-on for a verified domain of your company. Use the **Single sign-on settings** link under this option to go to the **Single sign-on** tab.
:::

## Check the single sign-on settings

Users of your company can sign in with their Microsoft or Google work account. Each sign-in button appears under the sign-in form after you set up and turn on the provider.

1. In **Security**, click the **Single sign-on** tab ①.
2. Read the message above the provider list ②. You must verify an email domain of your company before you turn on single sign-on.
3. Review the providers ③. The list shows **Microsoft** and **Google**, with the columns **Provider**, **Company**, **Who can sign in** and **Status**. A provider that you have not configured shows the status **Not set up**.

   ![Single sign-on tab: message, providers, Add domain and First sign-in default group](/static/img/cloud/user-guide/2-9-sso.webp)

The **First sign-in default group** ⑥ section sets the fallback group that a user joins at first sign-in when an identity provider or LDAP directory has no default groups configured.

## Add and verify an email domain

1. On the **Single sign-on** tab, click **Add domain** ⑤ in the message or in **Verified domains**.
2. In the **Add domain** dialog, in **Domain** ①, type the part of the email address after @, for example **fpt.com**.
3. Click **Add** ②.
4. Verify the domain with a DNS record. For the steps, see [Verify your email domain](./google-single-sign-on.md#step-1-verify-your-email-domain).

   ![Add domain dialog with the Domain field and the Add button](/static/img/cloud/user-guide/2-9-add-domain.webp)

Single sign-on lets in only accounts whose email is in a verified domain.

## Set up Microsoft sign-in

Before you start, register an app in Microsoft Entra ID (Azure portal → App registrations → New registration, accounts in this organizational directory only) and create a client secret.

1. In the row **Microsoft**, click **⋯** ①.
2. Click **Set up** ②.

   ![Provider row menu with the Set up action](/static/img/cloud/user-guide/2-9-sso-setup-menu.webp)

3. Copy the **Redirect URI** ①. Add it as a Web redirect URI of the app registration in Entra ID.
4. In **Application (client) ID** ② and **Client secret** ③, type the values of the app registration.
5. In **Directory (tenant) ID** ④, type the tenant ID or a verified domain, for example company.onmicrosoft.com. Only accounts of this tenant can sign in.
6. Optional: in **Default groups** ⑤, select groups. They do not apply to people that you invite, who get the roles and groups of the invitation.
7. Keep **Show the button on the sign-in page** ⑥ selected.
8. Click **Save** ⑦.

   ![Sign in with Microsoft dialog: redirect URI, client ID, client secret, tenant ID, default groups and Save](/static/img/cloud/user-guide/2-9-sso-microsoft.webp)

## Set up Google sign-in

For the full procedure, including the steps in Google Cloud console, see [Set up single sign-on with Google Workspace](./google-single-sign-on.md).

Before you start, create an OAuth client ID of type Web application in Google Cloud console (Google Auth Platform → Clients). Verify your email domain first (see [Add and verify an email domain](#add-and-verify-an-email-domain)).

1. In the row **Google**, click **⋯**, then click **Set up**.
2. Copy the **Redirect URI** ①. Add it to the Authorized redirect URIs of the OAuth client.
3. In **Client ID** ② and **Client secret** ③, type the values of the OAuth client.
4. In **Google Workspace domains** ④, select your verified domain.
5. Optional: in **Default groups** ⑤, select groups. They do not apply to people that you invite, who get the roles and groups of the invitation.
6. Keep **Show the button on the sign-in page** ⑥ selected.
7. Click **Save** ⑦.

   ![Sign in with Google dialog: redirect URI, client ID, client secret, Google Workspace domain, default groups and Save](/static/img/cloud/user-guide/2-9-sso-google.webp)

:::note
A company Microsoft or Google account is not enough to open your company. [Invite each person](./users.md#invite-a-new-user) first. The person clicks **Join company** in the invitation email, then signs in and gets the roles and groups of the invitation. A user who is already in your company signs in as the same user.
:::

## Turn on the IP allowlist

The IP allowlist controls which IP addresses can sign in to your company.

1. In **Security**, click the **IP allowlist** tab ①.
2. Check the **Policy** status ②. When it shows **Off**, all IP addresses are allowed.
3. Turn on **Turn on the IP allowlist** ③ to start monitoring or blocking.

   ![IP allowlist tab with the Policy status and the Turn on the IP allowlist switch](/static/img/cloud/user-guide/2-9-ip-allowlist.webp)

:::important
If you block your own IP address, you cannot sign in. Add your IP address first.
:::

## Related topics

- [Set up single sign-on with Google Workspace](./google-single-sign-on.md)
- [Users](./users.md)
- [Groups](./groups.md)
- [Your account](../getting-started/your-account.md)
