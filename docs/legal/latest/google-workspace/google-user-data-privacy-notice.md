---
id: google-user-data-privacy-notice
title: Google User Data Privacy Notice
sidebar_label: Google User Data Privacy Notice
sidebar_position: 1
description: How Akabot accesses, uses, stores, shares and deletes data received through Google sign-in and Google connections.
displayed_sidebar: legalSidebar
---

# Google User Data Privacy Notice

This notice explains how FPT IS COMPANY LIMITED ("Akabot", "we") accesses, uses, stores and shares Google user data in Akabot Suite. It supplements the [Privacy and Data Processing Policy](../privacy-and-data-processing-policy.md). If the two differ about Google user data, Section 10.1 of the Privacy and Data Processing Policy applies.

It covers two features:

- **Sign in with Google**, which identifies you.
- **Google connections** in Integration Service, which let your company's automations work with Gmail, Calendar, Drive, Sheets and Docs.

It applies when these features use a Google OAuth client operated by Akabot. If your company uses its own OAuth client or service account, its own privacy terms also apply.

## 1. Data we access

**Sign in with Google** uses `openid`, `profile` and `email`: your Google account identifier, email address, name and basic profile, including your Google Workspace domain where applicable.

**Google connections** access the data below only after you connect an account. Google shows the permissions first, and you may be able to decline some. Available actions depend on what you grant. Connections also use `openid` and `email` to identify the connected account.

| Connection | Google permission | What automations can do |
| --- | --- | --- |
| Gmail | `https://mail.google.com/` | Read, search, send, reply to, forward, label, move and delete email, including permanent deletion; create drafts; read attachments |
| Gmail (optional) | `calendar.events` | Read, create, update and delete calendar events, and respond to invitations |
| Gmail (optional) | `calendar.calendarlist.readonly` | List the calendars in your calendar list |
| Gmail (optional) | `gmail.settings.basic` | Turn automatic replies on or off |
| Gmail (optional) | `drive.readonly` | Read Drive files to attach them to email |
| Google Drive | `drive` | Search, read, upload, download, copy, move, share and delete files and folders, and manage permissions and labels |
| Google Drive (optional) | `drive.labels.readonly` | List Drive labels |
| Google Sheets | `spreadsheets` | Read, create, edit and delete content in spreadsheets |
| Google Sheets | `drive.metadata.readonly` | Find and list spreadsheets |
| Google Sheets (optional) | `drive.file` | Work with Drive files used with Akabot, including trashing or permanently deleting spreadsheets |
| Google Sheets (optional) | `drive` | Work with spreadsheets in any Drive folder |
| Google Docs | `documents` | Read, create and edit documents |
| Google Docs (optional) | `drive.metadata.readonly` | Find and list documents |
| Google Docs (optional) | `drive.file` | Export, copy and trash documents used with Akabot |
| Google Docs (optional) | `drive` | Work with documents that Akabot did not create, and in any Drive folder |

The person creating a connection can see the permissions it requests and add or remove optional ones before continuing to Google. Some optional permissions are selected by default.

A Gmail connection also offers an HTTP request action, which automations can use for other requests within the permissions granted.

Google may describe a permission more broadly than the actions listed here. Connections can also watch for changes, such as new email, calendar events, files or spreadsheet rows, to start an automation your company has set up. We do not receive your Google password.

## 2. How we use it

We use Google user data only to:

- sign you in, create or link your account, and keep your name and email address up to date;
- create, check and maintain the connections you authorize;
- run the actions and triggers that you or your company configure, including when you are not signed in;
- show activity history and troubleshoot failures;
- protect the security of the service and comply with the law.

We do not use Google user data for advertising, to assess creditworthiness or for lending. We do not use it to create, train or improve artificial intelligence or machine learning models.

## 3. What we store

- **Account details:** your Google account identifier, email address and name.
- **Connection credentials:** access and refresh tokens, encrypted when stored.
- **Activity history:** the inputs and results of actions, and trigger events. These can contain Google content, such as email text, file details, spreadsheet values or document text.
- **Trigger state:** information needed to detect changes, which for Google Sheets can include the values of the monitored range.
- **Service and audit logs:** technical details, account identifiers and the time of events.

Your company's automations may store data elsewhere, under its control.

## 4. Sharing

We do not sell Google user data. We transfer it only:

- to your company's authorized users, administrators, automations and robots. A connection can be shared with others in your organization, whose automations then act with the access you granted;
- to services that your company chooses in an automation, such as another application or an AI provider, to provide the feature you or your company enabled and with the required consent. See the [AI Services and Data Processing Addendum](../ai-services-and-data-processing-addendum.md);
- to service providers that host or operate Akabot Suite for us, under confidentiality and data protection obligations;
- for security purposes or when required by law;
- as part of a merger, acquisition or sale of assets, after obtaining your explicit prior consent.

Our personnel do not read Google user data unless you give affirmative agreement to view specific data, it is necessary for security purposes or to comply with the law, or the data is aggregated and anonymized for internal operations.

## 5. Limited Use

The use of information received from Google Workspace scopes will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 6. Security

Data is encrypted in transit, and connection credentials are encrypted at rest. Access is limited according to business need. Akabot tests the security of its products, including penetration testing every year and before major releases.

## 7. Retention and deletion

- **Connections:** deleting a connection removes its stored credentials from Integration Service. Its past activity history is not removed at the same time.
- **Activity history and trigger events:** not deleted automatically after a fixed period; deleted on request as described below.
- **Service and audit logs:** kept for as long as needed for security, troubleshooting and legal compliance.
- **Account details:** kept while the account is in use, and afterwards only as long as needed to meet legal obligations or resolve disputes.
- **Backups:** removed through our regular backup rotation.

To request access, correction or deletion of Google user data, contact your company administrator or support@akabot.com. We will respond within a reasonable period and as the law requires. Some records may be kept where the law requires it.

You can remove Akabot's access at any time at https://myaccount.google.com/connections. This stops further access but does not delete data already stored; use the contact above to request that.

## 8. Changes and contact

We will publish changes on this page. If we change how we use Google user data, we will notify you and ask for consent before using it in the new way.

FPT IS COMPANY LIMITED
Privacy: support@akabot.com
Website: https://akabot.com
